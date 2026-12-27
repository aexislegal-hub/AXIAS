# AXIA PLATAFORMA — Notificaciones y tareas programadas

Especificación para programación · versión 1.13 · 27/12/2026 · Cerebro de Axia Plataforma. Aprobaciones provisionales hasta la revisión final del usuario.

**Cambios de la v1.13 (27/12/2026, encargo de Axia NOMs):** aviso del mensaje escrito a Recursos Humanos (10).

**Cambios de la v1.12 (27/12/2026, PL-47 a PL-64 de Axia Compliance):** avisos de sus revisiones finales, guardia de emergencias y exámenes sin nombre (10).

**Cambios de la v1.11 (25/12/2026, PL-49 de Axia Compliance):** tope del 40 % por horas y faltas leves con reincidencia sin aviso de reporte (10).

**Cambios de la v1.10 (23/12/2026, PL-43 y PL-44 de Axia Compliance):** avisos de horario a la jefatura y textos de integridad (10).

**Cambios de la v1.9 (23/12/2026):** avisos inmediatos nuevos (3) y avisos de las especificaciones de Axia Compliance (10).

**Cambios de la v1.8 (22/12/2026):** avisos de trabajo flexible (3 y 10).

**Cambios de la v1.7 (22/12/2026):** avisos de cambios a las políticas y de puertas abiertas (10).

**Cambios de la v1.6 (22/12/2026):** avisos de vestimenta, fatiga, vehículos y viáticos de Axia Compliance (10).

**Cambios de la v1.5 (21/12/2026):** avisos de la entrevista inicial (5.2, corte del 06/12/2026) y del cuadro general de antigüedades de Axia RH (10).

**Cambios de la v1.4 (19/12/2026, encargos de Axia REPSE, Axia RH, Axia Compliance y Axia NOMs):** días inhábiles por autoridad y recorrido al siguiente día hábil (7.2); correos y enlaces para personas sin usuario, envíos de documentos a externos y envíos en lote con confirmación (8.5); Axia REPSE y los avisos nuevos de Compliance y NOMs en la integración (10).

**Cambios de la v1.3 (14/12/2026, encargos de Axia Compliance y revisión de la corrida 5 de Axia NOMs):** la alerta de riesgo del formulario de queja es inmediata (3); dirección para reportar un correo recibido por error, NOTIF_CORREO_REPORTES (5.1 y 9).

**Cambios de la v1.2 (13/12/2026, reporte de la corrida 5):** cómo se cuentan los días hábiles (7.2).

**Cambios de la v1.1 (09/12/2026, revisión de la corrida 4):** ejemplos de la regla de mes calendario (7.2; A1.1); qué avisos de la firma y de la NOM-035 salen de inmediato y cuáles pasan por la cola del turno (3; P4).

**Origen y fuentes:**
- encargo de Axia NOMs del 02/12/2026 «Notificaciones y tareas programadas» (C16: periodicidades por mes calendario, avisos de anticipación configurables y «vence hoy»; tareas diarias y mensuales; correo con dominio neutro, SMS o mensajería);
- encargo de Axia RH del 03/12/2026 (proveedores de correo y SMS en modo de prueba; aviso técnico solo para AEXIS);
- corte de «Usuarios y perfiles», sección 4, punto 14 (avisos de la plataforma), y decisiones 30, 31, 33, 34, 45 y 52;
- corrida 3 de Axia RH, regla común 2 (al correo solo va el aviso; el texto lo fija la plataforma);
- NOM-019, 6.2 (regla de mes calendario) y 6.3; NOM-035, 7.9 (calendario de avisos);
- reglas generales v1.4 (2.2 avisos técnicos solo para AEXIS; 4.7 bandeja; 4.16 avisos dentro del turno);
- usuarios v1.4 (8, 10, 11, 12, 17 y 20);
- calendario común v1.0, plan anual v1.1 y componentes de campo v1.0.

---

## 0. Qué es

Un solo motor que **calcula cuándo avisar, a quién, por qué medio y con qué texto**, y que guarda prueba de cada envío. Cada línea declara sus tipos de aviso; la plataforma los envía con las mismas reglas para todas.

| Concepto | Qué es | Dónde vive |
|---|---|---|
| **Pendiente** | Algo que una persona debe hacer, con fecha límite y «Resolver» | Bandeja (usuarios, 17) |
| **Notificación** | Un aviso que informa o recuerda; puede apuntar a un pendiente | Centro de notificaciones (la campana) y, según el tipo, correo, SMS o mensajería |
| **Tarea programada** | Proceso automático que calcula estados y genera avisos y pendientes | Servidor |

---

## 1. Diagnóstico jurídico (resumen)

| Tema | Hallazgo | Tipo |
|---|---|---|
| Notificación con efectos legales | Un aviso de la plataforma **no** es una notificación con efectos legales (aviso de rescisión, citatorios, comunicados que la ley ordena entregar). Esas se hacen en el módulo de la línea con la forma que exige la ley. El aviso solo informa que hay algo en el portal; la entrega se acredita con la puesta a disposición y su confirmación (DOC_PUESTA_DISPOSICION, decisión 31) | Obligación legal |
| Prueba del envío | El proveedor puede acreditar entrega al servidor del destinatario, no lectura. La prueba útil es la bitácora: qué se envió, cuándo, a qué medio, con qué texto y versión, si rebotó y si la persona entró por el enlace | Hallazgo |
| Datos personales | Correo, SMS y mensajería pasan por terceros y pueden verlos otras personas (teléfono compartido, bandeja vista por otro). Por eso el texto lleva lo mínimo: nunca salarios, datos de salud, resultados de la NOM-035, investigaciones, denuncias ni el contenido de un documento | Obligación legal (minimización) |
| Rastreo de lectura | Los píxeles de rastreo en el correo registran sin aviso cuándo y dónde se abrió. No se usan: la lectura se acredita cuando la persona entra por el enlace | Decisión de este proyecto |
| Desconexión | Hoy la LFT reconoce el derecho a la desconexión al terminar la jornada solo en teletrabajo (art. 330-E, fr. VI). Está en trámite una reforma que lo extiende a todas las personas trabajadoras (arts. 3o. Ter y 132): la aprobó la Cámara de Diputados en marzo de 2026 y una comisión del Senado, con cambios, en octubre de 2026; no estaba publicada en el DOF a la fecha de esta especificación. Por eso la regla del turno (reglas 4.16) se aplica desde ahora a **toda persona ligada a un alta**, sea Persona Trabajadora en su portal o usuario de la Empresa que es trabajador, para avisos que no son inmediatos | Obligación legal (teletrabajo) y decisión de este proyecto (anticipación) |
| Mensajería instantánea | Requiere que la persona la active (las plataformas de mensajería exigen la aceptación previa del destinatario) y que el aviso de privacidad la contemple | Obligación del proveedor y legal |

---

## 2. Medios (canales)

| Medio | Para qué | Reglas |
|---|---|---|
| **Plataforma** (campana y bandeja) | Todo aviso | Siempre se genera, aunque se use otro medio. Queda leído al abrirlo |
| **Correo** | Avisos, invitaciones, códigos y enlaces de un solo uso, correos al contador y a externos | Dominio neutro (NOTIF_DOMINIO), sin marca AEXIS ni Axia. Remitente visible: el nombre de la Empresa (NOTIF_REMITENTE_NOMBRE). Sin adjuntos, salvo las excepciones de la sección 6 |
| **SMS** | Códigos de un solo uso (firma, entrada al portal), riesgo grave e inminente, y avisos a quien no tiene correo | Máximo un mensaje corto: código, o «Tienes un pendiente en el portal de [Empresa]» con enlace |
| **Mensajería** (por ejemplo, WhatsApp Business) | Los mismos usos que el SMS | **Fase 2.** Solo si la persona la activa en su perfil (NOTIF_MENSAJERIA_ACTIVA, con fecha y hora) y el aviso de privacidad la contempla. Se desactiva cuando la persona quiera |
| **Notificación de la aplicación** | Igual que la campana | Fase 2, con la aplicación móvil |

**Destinos:**
- Personas Trabajadoras: TRAB_EMAIL y TRAB_TELEFONO de su expediente.
- Usuarios: el correo y celular de su usuario.
- Externos sin usuario (contador, contratistas, responsable externo): el correo que registró la línea.

---

## 3. Tipos de aviso (catálogo NOTIF_TIPO)

Cada línea registra sus tipos. Por cada tipo:

| Dato | Valores |
|---|---|
| Clave, línea y módulo | Por ejemplo, NOM035-VENCE, VAC-N1, PLAT-DOC-PORTAL |
| Destinatarios | Por perfil o función, calculados al enviar (nunca una lista fija de nombres). Regla 0.2: nadie recibe un pendiente sobre sí mismo |
| **Urgencia** | **Inmediata** (sale al momento, sin restricción de turno: riesgo grave, códigos que la persona pidió) · **Dentro del turno** (reglas 4.16; aplica a toda persona ligada a un alta, con su JORNADA_ID; a AEXIS y a externos no les aplica) · **Resumen diario** (se agrupa en un solo correo al día, dentro del turno si la persona está ligada a un alta) |
| Medios | Plataforma siempre; además Correo, SMS o Mensajería, según el tipo y la preferencia de la persona (sección 4) |
| ¿Crea pendiente? | Sí o No; si sí, cuál |
| ¿Es obligatorio? | Si es obligatorio, la persona no lo puede apagar; solo elige el medio entre los permitidos |
| Plantilla | Texto por medio, con variables permitidas (sección 5) |
| Anticipaciones | Para avisos de vencimiento (sección 7) |

**Qué es inmediato y qué no (09/12/2026, P4):** solo son inmediatos los códigos que la persona pidió en ese momento (firma, entrada al portal), los avisos de riesgo grave e inminente y la alerta a la Unidad de Atención cuando quien presenta una queja dice que está en riesgo (COMPLIANCE_QUEJA_RIESGO = Sí; usuarios, 7.2, 9; sin contenido, 14/12/2026). «Tienes un documento por firmar», los recordatorios de firma y las invitaciones y recordatorios de los cuestionarios de la NOM-035 son **dentro del turno** y pasan por la cola del motor. Ninguna línea ni función envía por su cuenta: todo envío pasa por el motor. **Desde el 22/12/2026** también son inmediatos, y solo para el responsable designado, la falla que compromete la seguridad de un vehículo y el aviso para bloquear la tarjeta de viáticos en una baja. El aviso de emergencia familiar también sale de inmediato a la jefatura y a RH, sin la causa. **Desde el 23/12/2026** también: a RH y al responsable de vehículos, un accidente con una persona trabajadora lesionada o una persona detenida; a la persona, la entrada recorrida y la excepción de descanso, porque cambian la hora en que se presenta, y la autorización de su emergencia familiar; a RH, «No me dejaron salir» y la petición de la vía directa. Ninguno dice de qué se trata en el correo.

Lo informativo va a la campana y, si el tipo lo pide, al correo. Lo que hay que hacer va a la bandeja (reglas 4.7). Un aviso no duplica un pendiente: lo enlaza.

---

## 4. Preferencias de la persona

- Cada usuario y cada Persona Trabajadora ve en su perfil «Cómo te avisamos» (NOTIF_PREFERENCIAS): por grupo de avisos, el medio entre los que permite el tipo.
- **Obligatorios:** no se pueden apagar (por ejemplo, documento por firmar, puesta a disposición, código pedido, riesgo grave).
- **Informativos:** se pueden apagar fuera de la campana.
- **Resumen diario:** hora del correo de resumen (NOTIF_RESUMEN_HORA, dentro del turno si es Persona Trabajadora).
- **Canales que ya fijó una línea:** si una línea fija medios para sus avisos (por ejemplo, VAC_NOTIFICACION_CANALES en vacaciones: Correo personal · App · Ambos), esa configuración manda para esos avisos. La plataforma siempre los muestra en la campana y la bandeja.

---

## 5. Contenido de los mensajes

### 5.1 Reglas
1. **Mínimo:** a quién va, de qué empresa, qué tiene que hacer, fecha límite y enlace.
2. **Nunca:** salarios o montos (salvo el correo del contador, decidido por el usuario), datos de salud, resultados de la NOM-035, contenido de investigaciones o denuncias, motivo de una baja o de una sanción, ni el documento.
3. **El enlace pide iniciar sesión,** salvo los enlaces y códigos de un solo uso que la especificación ya prevé (activación 72 horas, recuperación 1 hora, externos, contador), que vencen y quedan en bitácora (usuarios, 20).
4. **Lenguaje:** el de las pantallas (reglas 2.1), en español. Si la persona tiene TRAB_IDIOMA y existe plantilla validada en su lengua (componentes de campo, 8), se usa esa.
5. **Sin marcas:** sin AEXIS ni Axia en el remitente ni en el texto. Si un correo pide reportar un envío recibido por error, la dirección es NOTIF_CORREO_REPORTES, del dominio neutro; el nombre de la Empresa en el texto es NOTIF_REMITENTE_NOMBRE, que ya resuelve nombre comercial o razón social (14/12/2026).
6. Las plantillas las mantiene Administración AEXIS, con versión. Cada envío guarda la versión usada.

### 5.2 Plantillas de la plataforma

| Clave | Cuándo | Texto del correo (asunto · cuerpo) | Medios |
|---|---|---|---|
| PLAT-DOC-PORTAL | Puesta a disposición de un documento (corrida 3 de Axia RH) | «Tienes un documento nuevo en tu portal» · «Hola, [nombre]. [Empresa] puso a tu disposición el documento «[nombre del documento]» en tu portal. Entra para consultarlo y confirmar que tienes acceso.» | Plataforma + correo |
| PLAT-FIRMA | Documento por firmar | «Tienes un documento por firmar» · «[Empresa] te envió «[documento]» para firma. Fecha límite: [fecha].» | Plataforma + correo |
| PLAT-CODIGO | Código de firma o de entrada | SMS o correo: «Tu código para [firmar / entrar al portal de [Empresa]] es [código]. Vence en [n] minutos. No lo compartas.» | El que pidió la persona |
| PLAT-ACTIVACION | Alta de usuario | «Activa tu acceso» · enlace de un solo uso (72 horas) | Correo |
| PLAT-RECUPERACION | Contraseña olvidada | «Restablece tu contraseña» · enlace de un solo uso (1 hora) | Correo |
| PLAT-INVITACION-PORTAL | Primera vez que la persona tiene algo que hacer en el portal (decisión 45) | «[Empresa] te invita a tu portal» · qué tiene pendiente y enlace | Correo o SMS |
| PLAT-CONTADOR | Cálculo por aprobar (decisión 8) | Cálculo completo con botones «Aprobar» y «Hacer observaciones», de un solo uso, ligados a la versión | Correo |
| PLAT-CONTADOR-CONFIRMA | Alta o cambio de CONTADOR_CORREO | «Confirma tu correo» | Correo |
| PLAT-ORGANIGRAMA | Cambio en un atributo legal del puesto (usuarios, 5) | Aviso a Consultoría | Plataforma + correo |
| PLAT-LINEA-SUSPENDIDA | Suspensión de una línea (decisión 33) | «La línea [X] está suspendida; no se están emitiendo sus alertas» | Plataforma + correo al Administrador y a Consultoría |
| PLAT-LINEA-CANCELADA | Cancelación (decisión 34) | Aviso con plazo de exportación y las advertencias de la decisión 34 (acceso al portal, conservación, arts. 804 y 805 LFT) | Correo al Administrador, con acuse en la plataforma |
| PLAT-ENTREVISTA | Documento de la entrevista validado u observado | «Tu documento «[nombre]» fue validado» / «tiene observaciones» | Plataforma + correo |
| PLAT-ENTREVISTA-VENCE | Documento de la entrevista por vencer, vencido o marcado como revocado (entrevista inicial, 2.2) | «Tu documento «[nombre]» vence el [fecha]» / «venció»; qué se detiene, si algo se detiene, y enlace para subir el nuevo | Plataforma + correo al Administrador y a Consultoría |
| PLAT-ENTREVISTA-ESCALA | Documento sin validar al vencer CONSULTORIA_VALIDACION_DIAS | «Documento sin validar de [Empresa]» | Plataforma + correo a Administración AEXIS |
| PLAT-ENTREVISTA-CONFIRMA | Consultoría capturó datos o documentos por el cliente | «Revisa lo que capturó tu consultor» | Plataforma + correo al Administrador |
| PLAT-PERFIL-PUESTO | Cambio de puesto de un usuario (usuarios, 8.4) | Pendiente «Confirmar perfil de [nombre] por cambio de puesto» | Plataforma |
| PLAT-RESUMEN | Resumen diario | Lista de avisos del día que no son inmediatos | Correo |
| PLAT-CAL-INVITACION | Calendario común (5) | Invitación con datos mínimos | Plataforma + correo |
| PLAT-PAC-MES | Plan anual (5) | «Este mes tienes N pendientes en tu plan anual» | Plataforma + correo |
| PLAT-CAMPO-PERDIDA | Captura sin conexión borrada (componentes de campo, 1.3) | «Se perdió una captura sin enviar de [actividad]; hay que repetirla» | Plataforma + correo |

---

## 6. Excepciones de envío con documento

Por regla, al correo de la Persona Trabajadora no va ningún documento (decisión 30; corrida 3 de Axia RH). Las únicas excepciones son las que ya fijó Axia RH (usuarios, 12):
- **Recibos de nómina y CFDI:** los genera nómina, no la plataforma.
- **Documentos de la baja:** porque con la baja termina el acceso al portal.

Cualquier otra excepción la decide la línea y se registra aquí.

---

## 7. Tareas programadas y avisos de vencimiento

### 7.1 Cálculo diario
- Cada día, a las 00:05 de la zona horaria del centro (CENTRO_ZONA_HORARIA), una tarea recalcula los estados de periodicidades y plazos de todas las líneas activas: Al corriente, Por vencer, Vence hoy, Vencida. También genera los avisos y pendientes que tocan ese día. Los avisos «dentro del turno» se encolan para el turno de cada persona.
- El primer día de cada mes corren además las tareas mensuales: avisos «al iniciar el mes», corte del plan anual (PAC_CORTE_MENSUAL) y aviso de pendientes del plan del mes.
- Las líneas **suspendidas** no generan avisos (decisión 33); solo el aviso PLAT-LINEA-SUSPENDIDA.
- Si la tarea falla un día, al reanudarse recalcula desde el último día procesado. No se pierden avisos, pero no se reenvían avisos cuyo día ya pasó: se juntan en uno («Avisos atrasados»).

### 7.2 Regla de mes calendario (C16, común a todas las líneas)
Para una periodicidad de N meses con ancla en una fecha del mes M:
- **Vencimiento:** último día del mes M + N.
- **Día exacto:** la misma fecha del mes M + N (o el último día del mes si esa fecha no existe). Ese día sale el aviso «Vence hoy contado por días», que advierte que, contado por días, el plazo se excede al día siguiente.
- **Ejemplos:** ancla 15/03/2026 y N = 12: vence el 31/03/2027 y el aviso del día exacto sale el 15/03/2027. Ancla 31/01/2026 y N = 1: vence el 28/02/2026, y ese mismo día es el día exacto, porque el 31/02 no existe. Ancla 31/01/2026 y N = 12: vence el 31/01/2027 y el día exacto es el mismo.

Los **plazos en días** (de la norma, de la ley o internos) se cuentan en días naturales, salvo que la línea diga hábiles. Para días hábiles se usa el calendario de días inhábiles (diccionario, sección 5). **Corrección del 13/12/2026:** el cálculo **siempre** descuenta los fines de semana y los días de descanso obligatorio del calendario global. Además:
- en un plazo ante la autoridad, descuenta los días inhábiles **de esa autoridad** (CAL_INHABILES_AUTORIDAD: STPS, IMSS, INFONAVIT o SAT; 19/12/2026). Cada renglón de la tabla de plazos de la línea dice ante qué autoridad corre y si un vencimiento que cae en día inhábil **se recorre al siguiente día hábil** (por ejemplo, los informes cuatrimestrales del día 17); el motor no lo supone;
- en un plazo interno de la Empresa, descuenta los días de descanso que marque la Empresa.

No basta con descontar solo la capa de la autoridad: así se calcula hoy, y un plazo que cruza un día de descanso obligatorio vence un día antes de lo que debe.

Cada tabla de plazos lleva su unidad de cómputo; el motor no la supone.

### 7.3 Anticipaciones (NOTIF_ANTICIPACION)
Cada línea fija, por tipo de vencimiento, cuándo avisar antes del vencimiento, con valores editables por empresa dentro de un rango que fija la línea. Opciones del motor:
- n meses antes;
- n días antes;
- al iniciar el mes del vencimiento;
- el día exacto;
- el día del vencimiento;
- cada n días después de vencido, hasta que se resuelva.

Ejemplo ya decidido (NOM-035, 7.9): tres meses antes, un mes antes, al iniciar el mes, el día exacto («vence hoy», a AEXIS, RH y Dirección).

### 7.4 Escalamiento
Una línea puede declarar que, si un pendiente vence sin atenderse, se avise además a otra función (por ejemplo, a la jefatura del responsable o al Administrador de la Empresa). La plataforma ejecuta lo que la línea declare. Si el responsable perdió el acceso, el pendiente pasa a RH como vencido (usuarios, 17).

---

## 8. Envío, reintentos y prueba

### 8.1 Bitácora de envío (NOTIF_ENVIO)
Por cada aviso y cada medio se guarda:
- tipo y versión de la plantilla;
- destinatario (usuario o contacto) y medio;
- fecha y hora de creación, de envío programado y de envío;
- respuesta del proveedor (aceptado, entregado, rebotado, fallido) con su identificador;
- lectura en la plataforma y entrada por el enlace.

No se guarda el contenido de códigos ni de enlaces de un solo uso. Es inalterable, como el resto de la bitácora.

### 8.2 Reintentos
- Correo o SMS fallido: hasta tres reintentos en NOTIF_REINTENTO_HORAS.
- Si sigue fallando: un código de un solo uso pasa al otro medio disponible (correo ↔ SMS); un aviso queda solo en la plataforma.
- Si el proveedor está caído, los envíos se encolan. El aviso técnico («No hay proveedor de correo configurado», «Proveedor sin respuesta») lo ve solo Administración AEXIS (reglas 2.2).

### 8.3 Contactos inválidos
- Un rebote definitivo marca el contacto como inválido (NOTIF_CONTACTO_INVALIDO).
- RH recibe el pendiente «Corrige el correo de [nombre]»; se corrige en el expediente.
- No se reintenta a un contacto inválido hasta que se corrija.

### 8.4 Modo de prueba (encargo de Axia RH del 03/12/2026)
- Con NOTIF_MODO_PRUEBA = Sí, los correos y SMS solo salen a las direcciones de NOTIF_LISTA_PRUEBA; los demás se registran como «No enviado (modo de prueba)».
- Administración AEXIS ve una franja «Modo de prueba» en la plataforma.
- La firma con clientes no se habilita mientras el modo de prueba esté activo o no haya proveedores configurados (firma electrónica, IDV_SERVICIO y NOM151_SERVICIO siguen su regla).

---

### 8.5 Correos a personas sin usuario (19/12/2026)

Lo usan el contador (usuarios, 10), el órgano de administración (Axia Compliance), los externos con función y los contactos de los clientes de la prestadora REPSE (usuarios, 11).

1. **Sin adjuntos con datos de personas.** El correo lleva un enlace; lo que contiene datos de personas trabajadoras se consulta o descarga desde él. Un adjunto no se puede retirar; un enlace sí.
2. **Enlace:** aleatorio, ligado al destinatario, al contenido y a su versión. Vence a los NOTIF_ENLACE_DIAS días, al cambiar la versión de lo enviado o al cambiar el correo del destinatario. Si pide respuesta, sirve una sola vez para responder; puede seguir abierto para consulta hasta que venza.
3. **Página de respuesta:** muestra el resumen de lo que se aprueba, confirma u observa y pide confirmar. El texto es obligatorio donde la línea lo diga. Después muestra la constancia de la respuesta.
4. **Bitácora** (NOTIF_ENVIO_EXTERNO): destinatario, contenido con la huella de cada documento, fecha y hora de envío, entrega o rebote, aperturas, descargas y respuesta. Va al expediente del asunto y al paquete probatorio.
5. **Envío en lote:** la plataforma prepara la lista (destinatario, contenido, faltantes); el responsable la revisa, quita o corrige y confirma una vez. Nunca hay envío automático a un externo.
6. **Rebote:** pendiente para el responsable de corregir el correo y reenviar; el enlace anterior se anula.
7. **Remitente:** el dominio neutro y NOTIF_REMITENTE_NOMBRE; sin marca AEXIS ni Axia. Excepción: los productos de AEXIS para prospectos (autodiagnósticos) salen a nombre de AEXIS con AEXIS_RAZON_SOCIAL, desde el dominio de AEXIS y con AEXIS_CORREO_RESPUESTAS como dirección de respuesta, para que «responda este correo» llegue a AEXIS (19/12/2026, encargo de Axia NOMs).

## 9. Escenarios

| Escenario | Qué pasa |
|---|---|
| Persona sin correo ni celular | Aviso solo en el portal. RH recibe el pendiente «Registra un medio de contacto». Mientras tanto, lo que requiera acción se resuelve en papel por la línea |
| Persona de vacaciones o con permiso | Los avisos «dentro del turno» se encolan hasta su regreso. Los inmediatos salen. La línea decide si el pendiente se reasigna |
| Aviso generado a las 23:00 para alguien del turno matutino | Se encola y sale al inicio de su turno |
| Riesgo grave e inminente a las 03:00 | Sale de inmediato por SMS y plataforma a los puestos de aviso (NOM-030, 3.9) |
| Baja de la persona | Dejan de salir sus avisos. Excepción: los documentos de la baja (sección 6) |
| Línea suspendida | Sin avisos de la línea; aviso expreso al Administrador y a Consultoría |
| Cambia la plantilla de un aviso | Los avisos ya enviados conservan su versión en la bitácora |
| Proveedor de correo caído un día | Los envíos se encolan y salen al restablecerse. Los códigos pasan a SMS |
| La persona pide un código diez veces en un minuto | Límite de envíos por persona y hora (NOTIF_LIMITE_CODIGOS); el exceso queda en bitácora y se avisa a AEXIS |

---

## 10. Integración con las líneas

| Línea | Qué toma | Qué decide la línea |
|---|---|---|
| Axia RH | Motor, plantillas de la plataforma, preferencias, bitácora. Vacaciones N-1 a N-6 con VAC_NOTIFICACION_CANALES. Cuadro general de antigüedades (21/12/2026): 30 días antes de la actualización anual, al recibir una objeción y 3 días hábiles antes de que venza el plazo para resolverla; a las personas del centro, «Se publicó el cuadro de antigüedades», dentro del turno | Sus tipos de aviso, textos de sus avisos y anticipaciones |
| Axia NOMs (19/12/2026: el aviso de valoración clínica de la NOM-035 va a AEXIS **por perfil**, nunca a una dirección fija) | Cálculo diario, regla de mes calendario, «vence hoy», anticipaciones, avisos inmediatos de riesgo grave | Sus tipos, destinatarios y anticipaciones (NOM-035, 7.9; NOM-019, 6.3; las demás) |
| Axia CYA | Recordatorios de sesiones (calendario), avisos con registro de lectura (reglas 4.8) | Sus tipos y anticipaciones |
| Axia Compliance | Motor y plantillas | Sus tipos. Las denuncias nunca generan avisos con contenido. Registra como NOTIF_TIPO los avisos de la sección 7 de sus especificaciones (canal y protocolo; Comité: asignación, empate, límites, revisión solicitada, integración bajo el mínimo, capacitación por vencer, cese, cruce de PLANTILLA_NUM en 15, revisión anual; trabajo híbrido: respuesta al 60 % del plazo y vencida, vencimiento del horario flexible, tope del 40 % (por horas desde el 25/12/2026, PL-49), mismo día tres semanas, registro remoto sin autorización), todos sin contenido del expediente (19/12/2026). **Desde el 22/12/2026:** vestimenta (respuesta a un ajuste por vencer, un día antes; ajuste temporal, 5 días antes; segunda orientación por la misma regla); fatiga (descanso corto al capturar horas extra o un rol; tercer aviso de una persona en 30 días naturales; resumen mensual por área); vehículos (licencia a 60 y 30 días, póliza a 30, revisión periódica, falla que bloquea, multa por comunicar en 5 días hábiles, y a los 10 y 20 días del mes de prescripción); viáticos (comprobación vencida: a la persona ese día y a RH el siguiente día hábil, y a los 10 y 20 días del mes de prescripción; tarjeta por bloquear el día de la baja). Todos van dentro del turno, salvo la falla que compromete la seguridad y la tarjeta por bloquear, que son inmediatos. **Cambios a las políticas:** petición por revisar (Consultoría), texto por aceptar (Administrador o, con advertencia, representante legal), plazo de revisión vencido (Administración AEXIS) y cambio por revisar por una reforma o un RIT nuevo (Consultoría y Administrador). **Puertas abiertas:** dos días hábiles antes de vencer, a quien responde; al vencer, a RH, o a la Dirección si el asunto es de RH; nunca con el resumen del asunto. **Trabajo flexible:** solicitud por responder y por vencer, fin del horario temporal, comprobación de una emergencia por vencer y consulta anual pendiente. **Desde el 23/12/2026** se registran los de la sección 7 de cada especificación. **Investigación:** reporte interno, apoyo pedido, informe por vencer, límite para decidir la rescisión, seguimiento a 30 días e informe anual de febrero; ningún correo lleva los tres datos del reporte. En una falta leve con hechos claros y reincidencia no hay aviso de reporte al Comité ni a la Unidad de Atención (25/12/2026, PL-49). **Vehículos:** sin importes, fotografías ni datos del accidente; ningún aviso a la persona menciona un acuerdo de pago ni un descuento. **Fatiga:** el correo no menciona fatiga, horas ni nombres. **Puertas abiertas:** dentro del turno; el correo no menciona el tema ni las palabras «puertas abiertas», «queja» o «denuncia». **Trabajo flexible:** el correo no menciona una emergencia, un motivo ni un horario; la vía directa sin atender pasa a otro usuario de RH o al Administrador solo como «Petición de horario vencida». **Canal:** tareas de las solicitudes de datos personales, solo a la Unidad de Atención. **Horarios que la jefatura no decidió,** flexibles o temporales: dos avisos iguales, uno al autorizarse y otro 2 días naturales antes del fin (TXT-TF-JEFATURA y TXT-TF-JEFATURA-FIN); ni el asunto ni el cuerpo dicen el tipo. **Actas de cierre anteriores a COMP-AC v1.4 sin FD-3:** tarea a la Unidad de Atención para completar COMPLIANCE_ACTA_AUDIENCIA, sin modificar el acta. **Integridad:** los textos de la especificación v1.4, 11.2. **Desde el 27/12/2026** rige la sección 7 (6 en COMP-PO-035) de la versión vigente de cada especificación. Lo que hay que cuidar: **riesgos psicosociales:** el correo dice solo que hay algo por ver; los avisos de los exámenes van al contacto de canalización y a AEXIS, sin el nombre, y nunca dicen «examen», «violencia» ni «NOM-035»; **emergencia familiar:** a los 10 minutos sin respuesta, a RH o a la guardia del turno, inmediato y sin la causa; **trabajo híbrido y flexible:** petición de revisión, suspensión sin resolver a los 7 y 10 días hábiles, y fin de un horario de la vía directa, 10 días antes, solo a RH y sin nombre en el correo; **TI:** tarea para eliminar una copia preservada sin asunto y aviso de que se requiere un tercero, sin persona ni folio; **código de ética:** «Contestar CE-8», con 30 días naturales y recordatorio cada 30; **contratistas:** al terminar el día, si falta avisar al contratista de una medida; **catálogo:** a Consultoría, cuando un dato agrega un documento al paquete o cuando Axia RH deja de estar Activa. Una denuncia que registró la persona señalada no genera ningún aviso distinto a la Empresa. **Mensaje escrito a Recursos Humanos** (usuarios, 12): aviso a RH dentro de su turno y pendiente en su bandeja; el correo dice solo «Tienes un mensaje por leer», sin el asunto ni el nombre. A la persona, su constancia de envío y el aviso de que hay respuesta |
| Axia REPSE (19/12/2026) | Cálculo diario, días inhábiles por autoridad, recorrido al siguiente día hábil, correos a externos y envíos en lote (8.5) | Sus tipos, anticipaciones y plazos (REPSE_TABLA_PLAZOS) |
| Aviso de privacidad (Axia RH) | Avisos a correo y celular personales; mensajería solo si la persona la activa | Encargo del 07/12/2026: verificar que el aviso contemple estos medios |

Cada línea registra sus tipos de aviso en el catálogo NOTIF_TIPO cuando programe. Mientras no lo haga, sus avisos actuales siguen funcionando con el envío que ya tienen. Al migrar, se respetan sus textos.

---

## 11. Decisiones técnicas del programador

1. Proveedores de correo, SMS y, en la fase 2, mensajería (los elige AEXIS; se prueban en modo de prueba).
2. Cola de envíos, reintentos y su almacenamiento.
3. Programación de las tareas diarias y mensuales por zona horaria del centro.
4. Configuración del dominio de envío (SPF, DKIM y DMARC) para que los correos no caigan en spam.

---

## 12. Pendientes de validación

1. Fase 2: mensajería instantánea y notificaciones de la aplicación móvil.
2. Los textos de los avisos de cada línea se revisan al migrarlos al catálogo.

---

## 13. Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| NOTIF_TIPO | Catálogo de la plataforma (cada línea registra sus tipos; lo administra AEXIS) | Registro: clave, línea, módulo, destinatarios por función o perfil, urgencia, medios, crea pendiente, obligatorio, plantilla, anticipaciones | Destinatarios nunca por nombre; regla 0.2 | Todo aviso |
| NOTIF_PLANTILLA | Catálogo, por tipo, medio y lengua | Texto con variables permitidas y versión | Sin variables de datos sensibles ni montos (salvo PLAT-CONTADOR) | Contenido |
| NOTIF_ENVIO | Sistema, por aviso y medio | Registro de la sección 8.1 | Inalterable | Prueba de envío |
| NOTIF_PREFERENCIAS | Persona o usuario | Medio por grupo de avisos; hora del resumen | Los obligatorios no se apagan | Medios de envío |
| NOTIF_RESUMEN_HORA | Persona o usuario | Hora | Dentro del turno para Personas Trabajadoras; 08:00 por omisión | Resumen diario |
| NOTIF_MENSAJERIA_ACTIVA | Persona | Sí / No, con fecha y hora de activación y desactivación | Solo en la fase 2 | Envío por mensajería |
| NOTIF_ANTICIPACION | Por tipo de vencimiento (la fija la línea; editable por empresa dentro del rango) | Lista de reglas de la sección 7.3 | Dentro del rango de la línea | Avisos previos y posteriores |
| NOTIF_CONTACTO_INVALIDO | Sistema, por correo o teléfono | Sí / No, con fecha y motivo | Se limpia al corregir el dato | Pendiente a RH; sin reintentos |
| NOTIF_DOMINIO | Configuración de la plataforma (AEXIS) | Dominio de envío | Neutro: sin AEXIS ni Axia | Remitente |
| NOTIF_REMITENTE_NOMBRE | Empresa | Texto | Por omisión, el nombre comercial o la razón social | Nombre visible del remitente |
| NOTIF_CORREO_REPORTES (14/12/2026) | Configuración de la plataforma (AEXIS) | Correo | En NOTIF_DOMINIO; sin AEXIS ni Axia; lo atiende Administración AEXIS | Texto «si lo recibió por error, avise a…» (5.1) |
| NOTIF_MODO_PRUEBA, NOTIF_LISTA_PRUEBA | Configuración de la plataforma (AEXIS) | Sí / No; lista de correos y teléfonos | Con Sí, no se habilita la firma con clientes | Envíos de prueba |
| NOTIF_REINTENTO_HORAS | Configuración de la plataforma (AEXIS) | Horas | 1 a 24; 2 por omisión | Reintentos |
| NOTIF_LIMITE_CODIGOS | Configuración de la plataforma (AEXIS) | Número por persona y hora | 3 a 20; 5 por omisión | Protección contra abuso |

Usa sin cambio: CENTRO_ZONA_HORARIA, JORNADA_ID, TRAB_EMAIL, TRAB_TELEFONO, TRAB_IDIOMA, VAC_NOTIFICACION_CANALES, DOC_PUESTA_DISPOSICION, CONTADOR_CORREO. El prefijo NOTIF_ queda reservado para esta función.
