# AXIA COMPLIANCE — POLÍTICA DE USO DE TECNOLOGÍAS DE LA INFORMACIÓN Y PROTECCIÓN DE DATOS

**Especificación para programación v1.6** · 25/12/2026 (v1.5 y v1.4, 23/12/2026; v1.3 y v1.2, 22/12/2026; v1.1, 21/12/2026; v1.0, 15/12/2026) · Hilo 3 de Axia Compliance (tecnologías de la información)

**Estado.** El usuario aprobó en revisión final el modelo maestro (corte 3, 15/12/2026; PR 13 y PR 14). Esta especificación sale de ese modelo. El usuario la aprobó el 15/12/2026, con los cuatro puntos propios de la especificación (5.1, 5.3, alerta de vulneraciones y textos de 11.2). La redactó el hilo 3 y se integró en `axia-compliance/especificaciones/` ese mismo día, con autorización del Cerebro.

**Cambios de la v1.6 (25/12/2026, Nota de Cerebro; revisión final del usuario, aprobada el 26/12/2026; PR 202).** Van marcados «(v1.6)». COMP-TI v1.2, COMP-TR v1.1 y COMP-TD v1.1: negativa a firmar (2.1, 5.1); quién ordena y quién ejecuta si hay conflicto (2.2, 2.3, V7, V8 y V19); consulta de registros de actividad (2.2 y V9 a V13); límites para negar lo que pide el canal (2.3 y V20); otros hechos (2.2 y 10); preservación urgente y eliminación (2.7 y 5.4); fecha límite y resguardo; TXT-TI-SINACUSE; diagrama y documentos de referencia (11.3); casos 28 a 40; tabla de marcas (17). Corrige la cita de la LFT, art. 330-F: es la fracción V. Pide la misma firma que ya pedía la v1.4. Análisis: `cortes/Corte - Revisión final de la política de tecnologías de la información.md`.

**Cambios de la v1.5 (23/12/2026, Nota de Cerebro; respuesta de Axia RH a RH-33 a RH-36).** Va marcado «(v1.5)»: Axia RH avisa cada cambio de REGISTRO_GEOLOC y el sistema prepara la versión nueva (2.1 y 9.1); caso 27. Ningún texto cambia.

**Cambios de la v1.4 (23/12/2026, Nota de Cerebro; revisión cruzada, aceptada por el usuario).** Van marcados «(v1.4)». COMP-TI v1.1 y COMP-TR v1.0.1: usos sin COMP-TD desde un dispositivo propio (7.6; 2.4), ubicación del registro de jornada (9.2) y persona revisada en la ruta e) (10.9; 2.3 ya lo decía). Pide firma nueva por los apartados 7, 9 y 10 (5.1). Sin variables nuevas.

**Cambios de la v1.1 (21/12/2026, Nota de Cerebro).** Van marcados «(v1.1)»: COMPLIANCE_TIC_CANALES en lugar de TELE_CANALES y TELETRABAJO_EMPRESA definida (V14, 12.1 a 12.3; Axia Plataforma, 19/12/2026); fecha de borrado del perfil para el acta de devolución (2.4 y 9.1) y cita del artículo de herramientas digitales con REF_ART_51 (0 y 9.1) (Axia RH, 21/12/2026); COMPLIANCE_TIC_ACUSE_VIGENTE por persona para la NOM-037 (8, 9.2 y 14; Axia NOMs, 19/12/2026); nombres de los eventos hacia Axia CYA (9.3; Axia Plataforma, 19/12/2026).

**Cambios de la v1.2 (22/12/2026, Nota de Cerebro; carátula de las políticas, aprobada por el usuario).** Van marcados «(carátula)». La fecha de vigencia se captura antes de la firma y la publicación ya no la escribe; paso «Revisada» antes de firmar. Reglas y formato: `modelos/Carátula de las políticas.md`. Variables: PL-19.

**Cambios de la v1.3 (22/12/2026, Nota de Cerebro; aprobada por el usuario el mismo día, PR 151).** Sección 17, nueva: qué puede cambiar cada cliente, conforme a la regla común de cambios del cliente. Variable nueva para que el sistema aplique lo que se cambie. Los textos de la política no cambian.

**Qué cubre y qué no.**
- **Cubre** lo que es propio de Axia Compliance:
  - la configuración, generación, publicación, firma y revisión periódica de la política COMP-TI;
  - el flujo de las órdenes de preservación y de revisión (COMP-TR), incluida la ruta que nace del canal de denuncias;
  - la autorización de dispositivos personales (COMP-TD);
  - el registro de incidentes de seguridad y del aviso de vulneraciones;
  - el tablero de cumplimiento de la categoría «Tecnologías de la información»;
  - las integraciones con Axia RH, Axia NOMs, Axia CYA y Axia Plataforma.
- **No cubre:**
  - la ejecución técnica de la revisión o de la preservación en el servicio de correo o de archivos de la Empresa (Google Workspace, Microsoft 365 u otros): la hace el responsable de TI fuera de la plataforma; la plataforma solo guarda la orden, la constancia y el resultado;
  - la gestión de dispositivos (perfil de trabajo, borrado remoto): la hace la herramienta de la Empresa; la plataforma registra la autorización y crea la tarea;
  - el contenido de la carta responsiva, la asignación de correo y el aviso de privacidad (Axia RH).
- **Precedencia.**
  - Accesos, perfiles, firma, folios, bitácora y conservación: mandan las especificaciones de Axia Plataforma.
  - Procedimiento, estados, plazos, validaciones y textos de esta política: manda esta.
  - Si chocan, el programador no elige: reporta a AEXIS. Los choques conocidos están en la sección 15.

**Fuente normativa** (verificada en el corte; [PV] = por verificar).
- CPEUM, art. 16 (inviolabilidad de las comunicaciones privadas).
- SCJN, 2a./J. 17/2025 (11a.), registro 2030393: las comunicaciones en herramientas de trabajo relacionadas con el objeto de la empresa no son comunicaciones privadas [confirmada en una publicación oficial de la SCJN el 25/12/2026; cotejo literal en el Semanario: PV]. Nació de un asunto de competencia económica: en materia laboral se invoca por analogía. SCJN, 1a. CLIX/2011 y 1a. CLX/2011 (ADR 1621/2010): protegen también los datos que identifican la comunicación (v1.6, COMP-TI 9.5).
- LFT: arts. 47, fr. IX; 132, fr. III; 134, fr. VI; 135, fr. IX; 330-E, frs. V y VIII; 330-F, fr. V; 330-I; 516; 517, fr. I (última reforma DOF 14/05/2026).
- NOM-037-STPS-2023: 5.9, 6.6 y 8.1, inciso c).
- LFPDPPP (DOF 20/03/2025, última reforma 14/11/2025): arts. 5, 8, 9 fr. IV, 10, 12, 18, 19 y 20 (cotejo literal el 25/12/2026, Cámara de Diputados). Su reglamento no se ha publicado [PV].
- RIT de Axia RH: arts. 4, 51, 74, 75, 76, 80 a 85, transitorio quinto y Anexo C (conductas 8, 9, 19, 21, 35, 38, 55, 56, 58 y 59).

---

## 0. Convenciones

- **Variables.**
  - Se usan los nombres canónicos del diccionario único v1.24.
  - Los textos usan `{{VARIABLE}}` y `[SI …] … [FIN SI]`. Las marcas y las notas entre corchetes de los modelos nunca se imprimen.
  - Las variables nuevas (sección 12.3) se piden a Axia Plataforma (encargo PL-5 del 15/12/2026). Mientras no se registren, se programan con el nombre propuesto y el motor resuelve el alias.
- **Días.** «Días hábiles» son los de la Empresa (notificaciones v1.2, 7.2). «Días naturales» no descuentan nada. Las fechas límite de esta especificación no se recorren, salvo que se diga lo contrario.
- **Unidad de Atención.** El equipo de AEXIS que opera el canal (canal y protocolo, especificación v1.1, sección 0).
- **Personas facultadas.** Las dos personas de COMP-TI 2.2 (COMPLIANCE_TIC_AUTORIZA_REVISION_NOMBRE y COMPLIANCE_TIC_AUTORIZA_SUPLENTE_NOMBRE) y, solo cuando ambas tienen conflicto, el representante legal (REP_NOMBRE); si el conflicto también lo alcanza, un tercero que contratan el órgano de administración o los socios no involucrados (COMP-TI 10.2) (v1.6).
- **Responsable de TI.** COMPLIANCE_TIC_RESPONSABLE. Puede ser una persona trabajadora, un área o un proveedor externo; quien ejecuta en la plataforma es un usuario con la función calculada «Responsable de TI» (sección 10).
- **Arial** en todos los documentos generados. Ningún documento que recibe la Empresa lleva marca AEXIS ni Axia.

---

## 1. Arquitectura

### 1.1 Activación

| Condición | Qué se genera |
|---|---|
| LINEA_ESTADO de Axia Compliance = Activa | COMP-TI; COMP-TR (por orden); COMP-TD (por persona, solo con COMPLIANCE_TIC_DISPOSITIVOS_PERSONALES ≠ No se permiten) |
| LINEA_ESTADO de Axia Compliance ≠ Activa | Nada de este bloque. Axia RH sigue alertando «La Empresa no tiene la política de uso de tecnologías de la información» (paquete de contratación, módulo H) |

### 1.2 Bloques

1. **Implantación** (por empresa, una vez y en cada versión): configuración, generación, publicación, firma y capacitación (2.1; pantalla 3.1).
2. **Órdenes** (por caso): preservación y revisión con COMP-TR (2.2 y 2.3; pantalla 3.2).
3. **Dispositivos personales** (por persona): COMP-TD (2.4).
4. **Incidentes** (por reporte): registro y aviso de vulneraciones (2.5; pantalla 3.4).
5. **Preservaciones urgentes y eliminación** (2.7) (v1.6).
6. **Cumplimiento:** tablero de la categoría y plan anual (sección 8).

### 1.3 Dependencias

| Necesita | De | Si no está |
|---|---|---|
| Firma electrónica con código, por versión | Axia Plataforma (firma electrónica) | Firma autógrafa con escaneo cargado |
| Registro de políticas y acuses (art. 4) y alerta del transitorio quinto | Axia RH (encargo RH-9) | El tablero de esta línea calcula el porcentaje de firmas por su cuenta (CMP-TI-02) |
| Carta responsiva cuarta b), aviso 2 i) y asignación de correo, sexta, ajustados | Axia RH (encargos RH-6 a RH-8) | Se publica la política igual; aviso de choque 15.1 a Consultoría AEXIS |
| Expediente del canal (folio, persona investigadora, Unidad de Atención) | Canal y protocolo, especificación v1.1; usuarios 7.2 | La ruta e) de COMP-TR no se ofrece |
| Constancias de capacitación | Axia CYA (encargo CYA-2) | Captura de la fecha con evidencia cargada |
| Funciones calculadas «Responsable de TI» y «Autoriza revisiones de TI» | Axia Plataforma (encargo de la sección 14) | Solo Consultoría AEXIS captura las órdenes en nombre de quien firma, con la firma cargada |

---

## 2. Procesos

### 2.1 Implantación (por empresa)

| Paso | Qué pasa | Quién | Evidencia |
|---|---|---|---|
| 1 | Configuración: responsable de TI, personas facultadas, medio de incidentes, uso personal, dispositivos personales, herramientas de IA autorizadas, controles activos y periodicidad de revisión | Consultoría AEXIS con el Administrador de la Empresa | Variables de 12.3, con fecha y usuario |
| 2 | Generación de COMP-TI en Borrador con la configuración | Sistema | Documento en Borrador |
| 3 | Captura de la fecha de vigencia (COMPLIANCE_TIC_FECHA), con el resumen del cambio desde la versión 2; revisión («Revisada») y firma de la Empresa (representante legal) (carátula) | Administrador de la Empresa; firma REP_NOMBRE | COMPLIANCE_POL_REVISO_NOMBRE, _PUESTO y _FECHA; sello de firma; estado Firmada por la Empresa |
| 4 | Publicación en el portal de cada Persona Trabajadora activa e INTRANET_NOMBRE | Sistema | Estado Publicada |
| 5 | Firma de cada Persona Trabajadora (decisión T4) | Persona Trabajadora en su portal | Acuse firmado, o constancia de negativa (v1.6), por persona y versión (COMPLIANCE_TIC_ACUSE) |
| 6 | Carta compromiso COMP-CC con carácter «Revisión de herramientas digitales» de las personas facultadas y del responsable de TI | Cada una | COMP-CC vigente |
| 7 | Capacitación al ingreso y anual (decisión T5) | Axia CYA | Constancia por persona |

- **Altas nuevas:** COMP-TI llega como pendiente de firma al portal con el paquete de contratación (Anexo 3 de Axia RH, que ya la lista). El acuse del Anexo 3 cuenta como acuse firmado de la versión vigente si FIRMA_MODALIDAD lo firmó.
- **Negativa a firmar (v1.6; COMP-TI 15.2).** Recursos Humanos la registra con fecha y dos testigos, con el bloque común de negativa de Axia RH (RIT, 4.6); el documento queda a disposición de la persona en su portal. El acuse de esa versión se guarda con el tipo «Constancia de negativa» y vale desde su fecha, nunca hacia atrás (5.1). No genera falta por sí sola. Si la persona firma después, se conservan las dos constancias y rige la primera fecha.
- **Versión nueva:** cualquier cambio de las variables del paso 1 que cambie el texto impreso genera Borrador de versión nueva (COMPLIANCE_TIC_VERSION + 1). Los cambios que no cambian el texto (por ejemplo, el nombre de la persona suplente) también generan versión nueva, porque 2.2 imprime nombres; el sistema lo avisa antes de guardar.
- **Cambio de REGISTRO_GEOLOC (v1.5):** con el evento de Axia RH, y si COMP-TI está publicada, se genera el Borrador en automático (cambia el 9.2) y se avisa a Consultoría AEXIS y al Administrador, junto con el de COMP-RJ. Pide firma nueva, porque cambia el apartado 9 (5.1).

### 2.2 Orden de preservación o de revisión (casos a a d)

| Paso | Qué pasa | Quién |
|---|---|---|
| 1 | Solicitud (COMP-TR, parte A): tipo, caso, motivo, persona, herramientas, periodo, criterios, a quién se entrega y, si la hay, fecha límite. El sistema imprime el acuse de la persona (COMPLIANCE_TR_ACUSE) (v1.6) | Cualquier usuario de la Empresa con perfil RH, Administrador o Responsable de TI; o una persona facultada, y entonces firma la otra (V7) |
| 2 | El sistema valida (6.2) y asigna a la persona facultada que no tenga conflicto | Sistema |
| 3 | Orden (parte B): autoriza, autoriza con alcance reducido o no autoriza; quién ejecuta (V19, v1.6); declaración de no conflicto | Persona facultada; firma electrónica |
| 4 | Ejecución fuera de la plataforma | Quien señala la orden: el responsable de TI o, si tiene conflicto, otra persona o un proveedor (V19, v1.6) |
| 5 | Constancia (parte C): qué se revisó, resultado cargado, valor de integridad, comunicaciones protegidas y personales apartadas | Quien ejecuta; firma |
| 6 | Entrega del resultado a la persona señalada en A | Sistema (solo esa persona y quien ejecutó lo ven) |
| 7 | Aviso a la persona revisada (5.2) o diferimiento motivado | Persona facultada |
| 8 | Cierre de la orden; si se usa en un expediente disciplinario, vínculo al expediente de Axia RH | Quien recibió el resultado |

- **Preservación** sigue los pasos 1 a 5 sin lectura: la parte C solo describe qué se preservó, dónde queda en resguardo (COMPLIANCE_TR_RESGUARDO, v1.6) y su valor de integridad. No lleva criterios, entrega ni aviso. Una preservación puede convertirse en revisión con una orden nueva ligada (COMPLIANCE_TR_ORDEN_ORIGEN), sin repetir la preservación.
- **Caso c) requerimiento de autoridad:** la parte A la llena el representante legal o quien él indique; se carga el requerimiento.
- **Caso b) continuidad:** el motivo debe decir qué información de trabajo se busca.
- **Consulta de registros de actividad (v1.6; COMP-TI 9.5).** Tercer tipo de orden: consultar los registros de una persona determinada (ingresos, envíos, descargas) para verificar un posible incumplimiento. Sigue todos los pasos y validaciones de una revisión. No pide orden el monitoreo general de seguridad ni la atención de una alerta que no señala a nadie; cuando la alerta apunta a una persona y se quiere verificar un incumplimiento, sí. Nunca se consulta quién usó el canal (V15).
- **Conflicto de las dos personas facultadas (v1.6; COMP-TI 10.2).** Firma REP_NOMBRE. Si también tiene conflicto, el sistema avisa a COMPLIANCE_ORGANO_CONTACTO, con el enlace de un solo uso de la especificación de ética (9.4), que se requiere contratar a un tercero para ordenar; si esa variable está vacía, el aviso va a Consultoría AEXIS, que lo comunica fuera de la plataforma. El aviso no dice la persona ni los hechos. El tercero entra como usuario externo con función, solo para esa orden. Mientras tanto se ofrece la preservación (2.7). Con un único socio que dirige la Empresa y es la persona revisada no hay quien contrate: solo preservación o caso c).
- **Otros hechos (v1.6; COMP-TI 10.11).** En la parte C, quien ejecuta contesta «¿Aparecieron indicios de otro incumplimiento?» (COMPLIANCE_TR_OTROS_HECHOS). Con Sí, los describe sin ampliar la búsqueda. Lo ve solo quien ordenó o, en el caso e), la Unidad de Atención. **No se imprime en COMP-TR**, porque la persona revisada puede consultar la constancia. Ofrece dos botones: «Pedir una orden nueva» (precarga COMPLIANCE_TR_ORDEN_ORIGEN) y «Registrar en el canal de denuncias». Si se marca violencia, acoso, hostigamiento sexual o discriminación, el segundo es obligatorio.

### 2.3 Ruta e): revisión pedida desde el canal de denuncias (decisión T3)

| Paso | Qué pasa | Quién ve qué |
|---|---|---|
| 1 | La persona investigadora (o la Unidad de Atención) llena la parte A **dentro del expediente del folio**: persona, herramientas, periodo y criterios. Sin motivo ni hechos | Solo la Unidad de Atención y la persona investigadora |
| 2 | El sistema crea la orden en la Empresa con: folio EXP_FOLIO_CANAL, persona, herramientas, periodo, criterios, «Entrega: Unidad de Atención» | La persona facultada asignada ve solo esos campos |
| 3 | Orden (parte B) | Persona facultada |
| 4 | Ejecución y constancia (parte C); el resultado se carga **directo al expediente del folio** | Responsable de TI carga, pero al guardar pierde el acceso al archivo; el sistema no conserva copia fuera del expediente |
| 5 | La orden queda en la Empresa en estado «Entregada» sin resultado ni motivo | Persona facultada y Responsable de TI ven solo el estado |

- Si la persona revisada es una persona facultada o el responsable de TI, el sistema excluye a esa persona y asigna a la otra o a otro ejecutor. Si las dos facultadas tienen conflicto, sigue la regla de 2.2: representante legal y, si también lo tiene, un tercero que contratan el órgano de administración o los socios no involucrados (usuario externo con función, usuarios 11). El aviso dice «se requiere un tercero para una orden sobre herramientas digitales», sin persona ni folio (v1.6).
- **Límites para negar (v1.6; COMP-TI 10.9).** La persona facultada solo puede negar o reducir por: falta un dato, o excede lo que permite el apartado 10. Escribe la causa, que llega a la Unidad de Atención y a la persona investigadora. No puede preguntar por los hechos: la pantalla no tiene campo para pedirlos (V20).
- **Fecha límite (v1.6):** la persona investigadora puede señalarla para que el plazo de la investigación no venza por esperar la orden.
- Si la persona señalada en el folio es de AEXIS, la parte A la firma otra persona de AEXIS (regla heredada, usuarios 7.2).
- La bitácora registra la orden sin el motivo (bitácora y conservación, 2.4); el Administrador de la Empresa no ve el vínculo con el folio.

### 2.4 Dispositivos personales (COMP-TD)

*(v1.4)* **Usos sin COMP-TD** (COMP-TI 7.6), con cualquier valor de COMPLIANCE_TIC_DISPOSITIVOS_PERSONALES: portal de la persona (documentos, acuses, firmas, solicitudes y avisos), canal de denuncias y registro de jornada (J3). El sistema no los bloquea por el tipo de dispositivo, no exige autorización y no instala nada en él. Quien no quiera usar su dispositivo tiene otro medio: equipo de la Empresa, papel o el medio alterno del módulo 9. Los demás sistemas de la Empresa siguen la configuración y los pasos siguientes.

1. La Persona Trabajadora solicita en su portal: dispositivo y herramientas.
2. El responsable de TI autoriza o niega (motivo obligatorio si niega).
3. Firma la persona y el responsable de TI. Estado Vigente.
4. La persona revoca en su portal cuando quiera: estado Revocada; tarea para el responsable de TI «Borrar el perfil de trabajo» (o «Cerrar sesiones», con Solo navegador) con plazo de 1 día hábil.
5. En la baja (Axia RH) o en el reporte de pérdida o robo: la misma tarea, con fecha límite el último día laborado o el día del reporte; queda en el acta de devolución (Axia RH) cuando es por baja. *(v1.1)* Al cerrar la tarea de una baja, el responsable de TI registra la fecha del borrado, que llega a Axia RH como `DEV_PERFIL_BORRADO_FECHA`. Con «Cerrar sesiones» (Solo navegador) no hay perfil que borrar y no se envía fecha. Sin fecha, Axia RH genera el acta sin la línea y avisa a su equipo; no detiene el pago.
6. Si COMPLIANCE_TIC_DISPOSITIVOS_PERSONALES cambia a «No se permiten», todas las autorizaciones vigentes pasan a «Por retirar» y se crean las tareas de borrado con plazo de 10 días naturales y aviso a cada persona.

### 2.5 Incidentes y vulneraciones

1. Reporte: formulario del portal (siempre disponible) además del medio COMPLIANCE_TIC_INCIDENTES_MEDIO. Campos: qué pasó, cuándo, qué herramienta o información, si hay datos personales (Sí · No · No sé).
2. El responsable de TI registra la contención y cierra la parte técnica.
3. Con datos personales = Sí o No sé: aviso el mismo día a quien atiende AVISO_CORREO_DATOS (usuario con función «Datos personales» de la Empresa, o el Administrador de la Empresa si no hay).
4. Esa persona registra la evaluación: ¿afecta de forma significativa los derechos patrimoniales o morales de las personas titulares? (Sí · No), con razones.
5. Con Sí: registro del aviso a las personas titulares (fecha, medio, número de titulares, texto enviado). Alerta roja si pasan 2 días naturales sin aviso registrado [criterio operativo aprobado por el usuario el 15/12/2026: la ley dice «de forma inmediata»; el sistema no fija un plazo legal].
6. Si el incidente sugiere un incumplimiento, botón «Solicitar preservación» (abre COMP-TR caso a o d prellenada).
- **Nunca** se abre expediente disciplinario desde el reporte en sí. El reporte no lleva campo de «responsable» del incidente.

### 2.6 Revisión periódica

- Alerta a Consultoría AEXIS y al Administrador de la Empresa 30 días antes de COMPLIANCE_TIC_FECHA + COMPLIANCE_TIC_REVISION_MESES. La revisión termina con «Sin cambios» (registra fecha) o con versión nueva.
- Alerta por cambio normativo (tabla de vigilancia de AEXIS): reglamento de la LFPDPPP; reforma de desconexión digital.

### 2.7 Preservación urgente y eliminación (v1.6; COMP-TI 11.1 y 11.2)

1. **Urgente.** El responsable de TI registra «Suspendí el borrado automático» con herramientas, persona, fecha y hora. El sistema crea una orden Solicitada de tipo Preservación, con COMPLIANCE_TR_URGENTE = Sí, y avisa de inmediato a la persona facultada. Si se niega, queda la tarea de reactivar el borrado automático en 1 día hábil. Si el responsable de TI tiene conflicto, no ve el botón para esa persona: el sistema lo dirige a la persona facultada.
2. **Sin asunto.** Una preservación sin orden derivada, expediente, folio ni requerimiento ligado se elimina a los COMPLIANCE_TIC_PRESERVACION_MESES meses de COMPLIANCE_TR_EJECUCION_FIN. El sistema avisa 30 días antes a quien la ordenó, que puede ligarla a un asunto. Al vencer, tarea al ejecutor «Eliminar la copia»; registra COMPLIANCE_TR_ELIMINACION_FECHA. Se elimina la copia, no la orden ni su constancia (5.3).
3. **Con asunto.** La copia sigue el plazo del expediente al que se liga (5.3).

---

## 3. Pantallas

### 3.1 «Tecnologías de la información» (implantación; Consultoría AEXIS y Administrador de la Empresa)
- Tarjetas por paso de 2.1 con semáforo.
- Configuración (formulario de 12.3) con ayuda: «Marca solo los controles que tu Empresa tiene activos hoy. La política los declara a las personas; declarar uno que no existe debilita la prueba».
- Si CORREO_AUDITORIA = Sí, «Registro de actividad del correo» aparece marcado y bloqueado; si = No, aparece deshabilitado con la nota «Actívalo primero en la configuración del paquete de contratación».
- Porcentaje de firmas de la versión vigente y lista de pendientes (sin datos personales más que nombre y centro).

### 3.2 «Órdenes de revisión» (personas facultadas, responsable de TI, representante legal)
- Lista: folio COMP-TR, tipo, caso, persona revisada, estado, fechas. Las de caso e) muestran «Denuncia» sin folio del canal para el responsable de TI y solo el folio para la persona facultada.
- Ficha de la orden en tres partes; las partes no propias son de solo lectura.
- El RH y el Administrador de la Empresa solo ven las órdenes que solicitaron, sin resultado salvo que sean destinatarios.

### 3.3 «Mis dispositivos» (portal de la Persona Trabajadora)
- Solicitud, estado, revocar. Texto fijo: TXT-TI-DISP.

### 3.4 «Incidentes» (responsable de TI y persona de datos personales)
- Lista y ficha con las dos secciones de 2.5. El Administrador de la Empresa ve conteo por estado, no el contenido.

---

## 4. Estados

### 4.1 Orden COMP-TR (COMPLIANCE_TR_ESTADO)

| Estado | Entra cuando | Sale a |
|---|---|---|
| Solicitada | Se guarda la parte A | Autorizada; No autorizada; Cancelada (por quien solicitó, antes de B) |
| Autorizada | Firma de la parte B | En ejecución |
| No autorizada | Firma de la parte B con negativa | — |
| En ejecución | El responsable de TI la abre | Entregada |
| Entregada | Firma de la parte C con resultado cargado o, en una preservación, con el lugar de resguardo (v1.6) | Cerrada |
| Cerrada | Aviso registrado o diferimiento motivado; o vínculo a expediente | — |

### 4.2 Documentos

| Documento | Estados |
|---|---|
| COMP-TI | Borrador → Revisada (carátula) → Firmada por la Empresa → Publicada → Sustituida |
| COMP-TD | Solicitada → Vigente / Negada → Revocada / Por retirar → Retirada (tarea de borrado cumplida) |
| Incidente | Reportado → Contenido → Evaluado (si aplica) → Cerrado |

---

## 5. Reglas de cálculo

### 5.1 Acuse vigente
COMPLIANCE_TIC_ACUSE_VIGENTE(persona) = Sí si la persona firmó la versión Publicada vigente **o** una versión anterior y la vigente no cambió los apartados 3, 7, 9 o 10 ni agregó una obligación en otro (COMP-TI 15.2, v1.6). Cada versión nueva guarda qué apartados cambiaron (COMPLIANCE_TIC_APARTADOS_CAMBIADOS), para no exigir firma nueva por un cambio de nombre en 2.2. [Aprobado por el usuario el 15/12/2026.]

- **Esta regla admite la «Constancia de negativa» (v1.6)** del registro de políticas de Axia RH (RIT, especificación, registro de políticas). Con fecha, dos testigos y archivo, cuenta como acuse de esa versión desde su fecha. Vale para V9, CMP-TI-02, la conducta 21 y COMPLIANCE_TIC_ACUSE_VIGENTE que lee Axia NOMs. Nunca convierte en exigible algo anterior a esa fecha.
- **COMPLIANCE_TIC_ACUSE distingue el tipo (v1.6):** «Firma» o «Constancia de negativa», los mismos valores que COMP-CE y COMP-AN. COMP-TR imprime el tipo, la versión y la fecha. En pantallas, tablero y exportaciones, la constancia nunca aparece como firma.
- **Consultoría marca si una versión agrega una obligación (v1.6)** al publicarla; con Sí, pide firma nueva aunque el apartado no sea 3, 7, 9 o 10.

### 5.2 Aviso a la persona revisada (COMP-TI 10.10)
- Caso b): fecha límite = el día hábil siguiente a COMPLIANCE_TR_EJECUCION_INICIO, si no se avisó antes.
- Casos a), c), d): al concluir el asunto; el sistema pide registrar el aviso o el diferimiento al pasar a Cerrada. El diferimiento solo admite dos causas: «Compromete una investigación en curso» y «Lo impide la autoridad» (v1.6).
- Si el resultado viene de una denuncia y se usa en un expediente, la copia para la persona va sin los datos que permitan identificar a quien denunció (COMP-TI 10.10, v1.6).
- Caso e): no se avisa desde la Empresa; la Unidad de Atención decide en el expediente del folio.

### 5.3 Conservación (TABLA_CONSERVACION; encargo PL-5)
| Documento | Plazo | Inicio |
|---|---|---|
| COMP-TI y sus acuses | Mientras esté vigente y ANIOS_CONSERVACION_DISCIPLINARIOS años después de sustituida | Fecha de sustitución |
| COMP-TR con vínculo a expediente disciplinario | ANIOS_CONSERVACION_DISCIPLINARIOS | Cierre del expediente |
| COMP-TR de caso e) y su resultado | COMPLIANCE_ANIOS_CONSERVACION_DENUNCIAS (en el expediente del folio) | COMPLIANCE_FECHA_CIERRE del folio |
| COMP-TR sin expediente | ANIOS_CONSERVACION_DISCIPLINARIOS | Estado Cerrada |
| Copia preservada sin asunto (v1.6) | COMPLIANCE_TIC_PRESERVACION_MESES (2.7) | COMPLIANCE_TR_EJECUCION_FIN |
| COMP-TD | 1 año (aprobado por el usuario el 15/12/2026) | Revocada o Retirada |
| Incidentes y avisos de vulneración | ANIOS_CONSERVACION_DISCIPLINARIOS (aprobado por el usuario el 15/12/2026) | Cerrado |

---

## 6. Validaciones

### 6.1 Implantación
| # | Validación |
|---|---|
| V1 | No se genera COMP-TI sin COMPLIANCE_TIC_RESPONSABLE, las dos personas facultadas, COMPLIANCE_TIC_INCIDENTES_MEDIO, COMPLIANCE_TIC_CONTROLES con al menos un elemento y AVISO_CORREO_DATOS |
| V2 | Las dos personas facultadas son distintas, tienen relación vigente y puesto con funciones de dirección o administración; no son integrantes de la Unidad de Atención, personas consejeras ni del padrón del subcomité |
| V3 | «Registro de actividad del correo» en COMPLIANCE_TIC_CONTROLES ⇔ CORREO_AUDITORIA = Sí |
| V4 | COMPLIANCE_TIC_DISPOSITIVOS_PERSONALES = Con perfil de trabajo exige marcar «Gestión de dispositivos» en COMPLIANCE_TIC_CONTROLES y la confirmación «La Empresa tiene una herramienta que separa el perfil de trabajo» |
| V5 | No se publica COMP-TI sin firma de la Empresa |
| V6 | Alerta (no bloqueo) si INTRANET = Sí en alguna alta y CORREO_INSTITUCIONAL no es del dominio de la Empresa (encargo PL-6) |

### 6.2 Órdenes
| # | Validación |
|---|---|
| V7 | Quien firma la parte B ≠ COMPLIANCE_TR_PERSONA, ≠ su PERSONA_JEFATURA y ≠ quien solicitó |
| V8 | Si la persona revisada es una persona facultada, solo firma la otra; si ambas están impedidas, solo REP_NOMBRE; si REP_NOMBRE también lo está, solo el tercero de COMP-TI 10.2 (2.2). Mientras no se registre al tercero, solo se permite tipo Preservación o caso c) (v1.6) |
| V9 | Tipo Revisión o Consulta de registros de actividad (v1.6) con caso b) o d) sobre una persona con COMPLIANCE_TIC_ACUSE_VIGENTE = No: **bloqueo**, con el texto TXT-TI-SINACUSE. Casos a), c) y e): advertencia y confirmación |
| V10 | Caso e): COMPLIANCE_TR_FOLIO_CANAL obligatorio y existente; COMPLIANCE_TR_MOTIVO vacío; COMPLIANCE_TR_ENTREGA_A = Unidad de Atención |
| V11 | Casos a) a d): COMPLIANCE_TR_MOTIVO obligatorio, mínimo 30 caracteres |
| V12 | COMPLIANCE_TR_PERIODO_FIN ≥ COMPLIANCE_TR_PERIODO_INICIO; aviso si el periodo es mayor de 12 meses («¿Es proporcional?») |
| V13 | Parte C: COMPLIANCE_TR_HASH obligatorio si hay resultado o preservación; con tipo Preservación, COMPLIANCE_TR_RESGUARDO obligatorio; con los otros dos, COMPLIANCE_TR_EXCLUIDOS_PROTEGIDOS y _PERSONALES (pueden ser 0) y COMPLIANCE_TR_OTROS_HECHOS (v1.6) |
| V14 | Herramientas: solo de la lista de la Empresa (correo institucional, equipos de EQUIPO_DESCRIPCION con tipo TIC, sistemas de PUESTO_SISTEMAS, canales de COMPLIANCE_TIC_CANALES (v1.1)). **No existe opción para dispositivos ni cuentas personales** |
| V15 | Criterios de búsqueda: el sistema rechaza criterios que contengan EXP_FOLIO_CANAL, «denuncia», «canal», el nombre de la persona consejera o del canal (TXT-TI-PROTEGIDO) |
| V16 | Ninguna orden puede tener como persona revisada a la persona que denunció en un folio abierto, si el solicitante es la persona señalada en ese folio: el sistema rechaza sin decir por qué («No es posible registrar esta solicitud. Consulta a Consultoría AEXIS») y avisa a la Unidad de Atención |

| V19 (v1.6) | COMPLIANCE_TR_EJECUTA ≠ COMPLIANCE_TR_PERSONA y su PERSONA_JEFATURA ≠ COMPLIANCE_TR_PERSONA. Quien ejecuta declara que no tiene relación con los hechos; en el caso e), que no tiene con la persona una relación que afecte su imparcialidad. Si no puede declararlo, quien ordena designa a otra persona o a un proveedor |
| V20 (v1.6) | Caso e), parte B con negativa o alcance reducido: causa obligatoria, «Falta un dato» o «Excede lo que permite la política», con explicación de al menos 30 caracteres |
| V21 (v1.6) | COMPLIANCE_TR_FECHA_LIMITE, opcional, ≥ fecha de la solicitud |
| V22 (v1.6) | Constancia de negativa: fecha ≤ hoy, dos testigos distintos entre sí y de la persona, y archivo |

### 6.3 Dispositivos e incidentes
| # | Validación |
|---|---|
| V17 | Una autorización COMP-TD vigente por dispositivo |
| V18 | Incidente con datos personales = Sí no se cierra sin la evaluación de 2.5, paso 4 |

---

## 7. Plazos y avisos

| Evento | Aviso a | Cuándo | Contenido |
|---|---|---|---|
| Orden Solicitada | Persona facultada asignada | Al guardar | «Tienes una orden de {{tipo}} por autorizar» (sin persona ni motivo en el correo) |
| Orden sin parte B | Persona facultada y su suplente | 1 día hábil | Recordatorio; en caso e), también a la Unidad de Atención |
| Orden Autorizada | Responsable de TI | Al firmar | Sin persona ni motivo en el correo |
| Orden Autorizada sin parte C | Responsable de TI y persona facultada | 2 días hábiles; después, diario | Recordatorio |
| Orden con fecha límite (v1.6) | Quien tiene la parte pendiente y su suplente; en caso e), también la Unidad de Atención | 2 días hábiles antes y el día límite | Recordatorio, sin persona ni motivo |
| Preservación urgente (v1.6) | Persona facultada asignada | Al registrarla | «Hay una preservación urgente por ordenar» |
| Preservación sin asunto (v1.6) | Quien la ordenó | 30 días antes de su eliminación | 2.7, punto 2 |
| Otros hechos (v1.6) | Quien ordenó; en caso e), la Unidad de Atención | Al firmar la parte C | «Hay algo por revisar en la orden {{DOC_FOLIO}}» |
| Preservación por baja de puesto con NIVEL_ACCESO_INFO = Calificado | Personas facultadas | Al registrarse la baja en Axia RH | Sugerencia de preservar (recomendación del corte, TI-10); no se crea la orden sola |
| Aviso a la persona revisada, caso b) | Persona facultada | Día hábil siguiente a la ejecución | Alerta roja si no se registra |
| Persona revisada | Persona revisada (correo personal y portal) | Al registrar el aviso | TXT-TI-AVISO |
| Incidente con datos personales | Persona de AVISO_CORREO_DATOS | Al reportar | Sin contenido en el correo |
| Vulneración evaluada «Sí» sin aviso a titulares | Persona de AVISO_CORREO_DATOS y Administrador de la Empresa | 2 días naturales | Alerta roja |
| Firma pendiente de COMP-TI | Persona Trabajadora | A los 5 y 10 días naturales de publicada; después semanal | Recordatorio |
| Tarea de borrado de perfil | Responsable de TI | Según 2.4 | Alerta roja vencida |
| Revisión periódica | Consultoría AEXIS y Administrador de la Empresa | 30 días antes | 2.6 |

Los correos nunca llevan el contenido de una orden, un resultado ni un incidente (notificaciones, 5.1).

---

## 8. Tablero de cumplimiento y plan anual

**Categoría:** «Tecnologías de la información».

| ID | Obligación | Fuente | Cumple con | Regularizable (plan anual) | Referencia del plan |
|---|---|---|---|---|---|
| CMP-TI-01 | Política publicada | RIT, art. 51 [OBL para supervisar]; NOM-037, 6.6 y LFT 330-E, fr. V si hay teletrabajo [OBL]; LFPDPPP, art. 18 | COMP-TI en estado Publicada | Sí | 1 mes |
| CMP-TI-02 | Política firmada por el personal | RIT, art. 4 [OBL]; firma por decisión T4 | 100 % de Personas Trabajadoras activas con COMPLIANCE_TIC_ACUSE_VIGENTE (cuenta la constancia de negativa, v1.6); ámbar desde 90 % | Sí | 1 mes |
| CMP-TI-03 | Cartas compromiso de quienes autorizan y ejecutan | COMP-TI 2.2; COMP-CC v1.3 | COMP-CC vigente de las dos personas facultadas y del responsable de TI (si es persona; si es proveedor, contrato cargado) | Sí | 1 mes |
| CMP-TI-04 | Capacitación del personal | Decisión T5; para teletrabajo, NOM-037, 5.9 y 8.1 c), y LFT, 330-E, fr. VIII [OBL] | Dato de Axia CYA (CYA-2) | No (la programa Axia CYA) | — |
| CMP-TI-05 | Revisión periódica | COMP-TI 15.3 | Revisión o versión en los últimos COMPLIANCE_TIC_REVISION_MESES meses | Sí | 1 mes |
| CMP-TI-06 | Órdenes sin constancia | COMP-TI 10.8 | Ninguna orden Autorizada con más de 5 días hábiles sin parte C | No (operativa) | — |
| CMP-TI-07 | Borrado de perfiles pendiente | COMP-TI 7.2 | Ninguna tarea de borrado vencida | No (operativa) | — |

- Las órdenes, sus motivos, los resultados y los incidentes **no entran** al tablero ni al plan anual más que como conteo de pendientes (CMP-TI-06 y 07).
- **Matriz de Axia NOMs** *(v1.1)*: con teletrabajo, la fila N037-21 de la NOM-037 (6.6) lee CMP-TI-01 en «Cumple» y COMPLIANCE_TIC_ACUSE_VIGENTE = Sí de cada persona con TELETRABAJO_ACTIVO = Sí del centro. **No** lee el porcentaje de CMP-TI-02, que mide a todo el personal y podría estar en ámbar aunque todas las personas en teletrabajo hayan firmado, o al revés.

---

## 9. Integraciones

### 9.1 Axia RH
- **Registro de políticas (art. 4):** COMP-TI con versión, fecha y acuses por persona, incluidas las constancias de negativa (v1.6); cuenta para la alerta del transitorio quinto (RH-9).
- **Expediente disciplinario:** botón «Vincular a expediente» en una orden Cerrada (casos a, b, d); copia al expediente la orden, la constancia y el resultado para la audiencia (RIT, arts. 80 y 81). En caso e), el resultado llega solo por el informe de AEXIS (canal y protocolo, 9.1), sin datos que identifiquen a quien denunció (v1.6).
- **Baja:** lee la fecha de baja para las tareas de COMP-TD (2.4) y la sugerencia de preservación (7). (v1.1) Entrega `DEV_PERFIL_BORRADO_FECHA` (2.4, punto 5); la línea del acta la imprime Axia RH.
- **Ubicación del registro de jornada (v1.5):** lee REGISTRO_GEOLOC, con un evento en cada cambio (módulo 9 v1.8, 10).
- **Cita del artículo sobre herramientas digitales** *(v1.1)*: en el expediente y en las ayudas de pantalla se usa `REF_ART_51`, porque el número cambia según el cliente. El texto impreso de COMP-TI no cita el número (regla del usuario del 18/12/2026).
- **Carta responsiva, aviso de privacidad y asignación de correo:** lee COMPLIANCE_TIC_USO_PERSONAL (texto de la cuarta b, RH-6) y COMPLIANCE_TIC_DISPOSITIVOS_PERSONALES (aviso 2 i, RH-7).
- **Anexo C:** tabla de correspondencia del corte (VIII, regla 7) como ayuda en el expediente; no impone conducta.

### 9.2 Axia NOMs
- NOM-037: evidencia del 6.6 (sección 8). *(v1.1)* Expone COMPLIANCE_TIC_ACUSE_VIGENTE (Sí/No y versión firmada), por persona y en solo lectura, de quienes tienen TELETRABAJO_ACTIVO = Sí; nada más de su expediente. La política de teletrabajo NOM037-PT remite a COMP-TI en 11.2.6 y 14.1; no cambia.

### 9.3 Axia CYA
- Curso «Uso de tecnologías de la información y protección de datos» (CYA-2): al ingreso, anual y en versión nueva con cambios en 3, 7, 9 o 10; módulo adicional para personas facultadas y responsable de TI. Entrega por persona la fecha de la última constancia.
- **Nota de Cerebro (19/12/2026, encargo de Axia CYA del 19/12/2026; corte `axia-compliance/cortes/Corte - Encargo de Axia CYA sobre el catálogo de capacitaciones.md`):**
  - **Eventos hacia Axia CYA (CA2).** «Designación en una función de Compliance» (COMPLIANCE_EVENTO_FUNCION_INICIO) y «Fin de una función de Compliance» (COMPLIANCE_EVENTO_FUNCION_FIN) (persona, fecha y función «TI») al agregar o quitar a una persona de COMPLIANCE_TIC_RESPONSABLE, COMPLIANCE_TIC_AUTORIZA_REVISION_NOMBRE, COMPLIANCE_TIC_AUTORIZA_SUPLENTE_NOMBRE o de las personas del apartado 2.2 de COMP-TI.
  - **Módulo de revisiones (TI-2), recomendado y no obligatorio (CA5; decisión del usuario del 19/12/2026 en Axia CYA).** Al autorizar o ejecutar una COMP-TR, si la persona no tiene TI-2 Vigente o Por vencer, la pantalla muestra un aviso que no bloquea: «Esta persona no tiene vigente el módulo de capacitación para revisiones. Puedes continuar.» El aviso queda en la bitácora de la orden.
  - Lectura de constancias (CA6): Axia CYA entrega por persona y POLCAP_ID POLCAP_ULTIMA_CONSTANCIA, POLCAP_VIGENCIA_ESTADO y la versión del curso (POLCAP v1.0, 1.6). Donde esta especificación usa «la fecha de la última constancia» para habilitar, advertir o calcular un indicador, se lee POLCAP_VIGENCIA_ESTADO: Vigente o Por vencer = con capacitación; Vencida o sin registro = sin capacitación. Sin Axia CYA, vale la fecha que capture la Empresa con evidencia cargada.

### 9.4 Axia Plataforma
- Firma electrónica (COMP-TI, COMP-TR partes B y C, COMP-TD).
- Folios COMP-TR y COMP-TD (DOC_FOLIO_TIPO).
- Bitácora: cada acceso a una orden y a su resultado; sin motivo para el caso e).
- Conservación (5.3). Funciones calculadas (sección 10).

---

## 10. Privacidad y accesos

| Quién | Ve | No ve |
|---|---|---|
| Persona facultada (y quien ordene en su lugar) | Partes A y B de las órdenes que le tocan; estado de la parte C; otros hechos, casos a) a d) (v1.6) | El resultado, salvo que sea destinataria; en caso e), el motivo |
| Responsable de TI | Partes A a C de las órdenes autorizadas | En caso e), el folio y el resultado una vez cargado |
| Destinatario del resultado | Toda la orden y el resultado | — |
| Administrador de la Empresa y RH | Órdenes que solicitaron; conteos del tablero | Órdenes de caso e); resultados que no les fueron entregados |
| Unidad de Atención | Órdenes de caso e) de sus folios, completas | Órdenes de otros casos |
| Persona revisada | Orden y constancia cuando se le avisa o en la audiencia | El resultado de otras personas; COMPLIANCE_TR_OTROS_HECHOS (v1.6) |
| Persona de datos personales | Incidentes con datos personales | Órdenes |

- **Funciones calculadas nuevas** (encargo a Axia Plataforma): «Responsable de TI» (sale de COMPLIANCE_TIC_RESPONSABLE cuando es persona; si es proveedor, usuario externo con función, usuarios 11) y «Autoriza revisiones de TI» (sale de las personas facultadas). Se pierden con la baja o el cambio de configuración. Ambas exigen COMP-CC vigente antes de actuar.
- **Regla de no cruce (V16):** ninguna consulta permite cruzar folios del canal con órdenes, cuentas o personas para quien no sea la Unidad de Atención.

---

## 11. Documentos

### 11.1 Catálogo

| Código | Documento | Modelo | Genera | Firma o acuse | Folio | Conservación |
|---|---|---|---|---|---|---|
| COMP-TI | Política de uso de tecnologías de la información y protección de datos | `modelos/Política de uso de tecnologías de la información y protección de datos (COMP-TI).md` | Sistema, por empresa y versión | Firma del representante legal; firma de cada Persona Trabajadora | No; versión | 5.3 |
| COMP-TR | Orden y constancia de revisión o preservación | `modelos/Orden y constancia de revisión o preservación (COMP-TR).md` | Sistema, por orden | Parte B: persona facultada; parte C: quien ejecuta | COMP-TR | 5.3 |
| COMP-TD | Autorización de uso de dispositivo personal | `modelos/Autorización de uso de dispositivo personal (COMP-TD).md` | Sistema, por solicitud | Persona Trabajadora y responsable de TI | COMP-TD | 5.3 |
| COMP-CC | Carta compromiso, carácter «Revisión de herramientas digitales» | `modelos/Carta compromiso (COMP-CC).md` v1.3 | Sistema, por persona y versión | La de COMP-CC | COMP-CC | La de COMP-CC |

### 11.2 Textos del sistema (plantillas cerradas; aprobados por el usuario el 15/12/2026; TXT-TI-SINACUSE, v1.6, el 26/12/2026)

| Clave | Texto |
|---|---|
| TXT-TI-SINACUSE | «Esta persona no tiene acuse vigente de la política de uso de tecnologías de la información. Mientras no la firme, o conste ante dos testigos que se negó a firmarla, solo puede ordenarse una preservación, sin leer el contenido.» (v1.6) |
| TXT-TI-PROTEGIDO | «Los criterios de búsqueda no pueden dirigirse a comunicaciones con el canal de denuncias, la persona consejera, la representación de las personas trabajadoras o su abogado. Ajusta los criterios.» |
| TXT-TI-AVISO | «Te informamos que el {{fecha}} se revisaron {{herramientas}} por {{caso}}, con la orden {{DOC_FOLIO}}. Puedes consultar la orden y su constancia en tu portal. Si tienes dudas, escribe a {{AVISO_CORREO_DATOS}}.» |
| TXT-TI-DISP | «Usar tu dispositivo para el trabajo es voluntario. La Empresa solo ve el estado de seguridad del perfil de trabajo, nunca tu información personal ni tu ubicación. Puedes retirar la autorización cuando quieras.» |
| TXT-TI-INCIDENTE | «Gracias por reportarlo. Reportar un incidente nunca es motivo de sanción. No intentes resolverlo por tu cuenta ni borres nada; el responsable de tecnologías de la información te contactará.» |

### 11.3 Diagrama y documentos de referencia (v1.6)
- COMP-TI imprime dos anexos, conforme a `modelos/Carátula de las políticas.md`, sección 4. **Anexo 1**, diagrama del apartado 10: `modelos/diagramas/COMP-TI.html`, igual para todos los clientes, en una página. **Anexo 2**, documentos de referencia: NOM-037 y política de teletrabajo, solo con TELETRABAJO_EMPRESA = Sí; política de registro de jornada, solo con REGISTRO_GEOLOC = Sí.
- Actualizar el Anexo 2 no genera versión que pida acuse. Como los apartados 10 y 11 son fijos (17), ningún cambio de un cliente modifica el diagrama.
- COMP-TR y COMP-TD no llevan anexos. COMP-TR imprime solo los renglones de su tipo y caso.

---

## 12. Variables

### 12.1 Reutilizadas (sin cambios)
PATRON_RAZON_SOCIAL, REP_NOMBRE, REP_CARACTER, FIRMA_SELLO_EMPRESA, FIRMA_SELLO_TRAB, LUGAR_FIRMA, FECHA_FIRMA, DOC_FOLIO, DOC_FOLIO_TIPO, TRAB_NOMBRE, PUESTO, PERSONA_JEFATURA, REGISTRO_GEOLOC (v1.4), INTRANET, INTRANET_NOMBRE, CORREO_INSTITUCIONAL, CORREO_AUDITORIA, CORREO_RETENCION_MESES, AVISO_CORREO_DATOS, CANAL_DENUNCIAS, EQUIPO_DESCRIPCION, PUESTO_SISTEMAS, NIVEL_ACCESO_INFO, EXP_FOLIO_CANAL, ANIOS_CONSERVACION_DISCIPLINARIOS, COMPLIANCE_ANIOS_CONSERVACION_DENUNCIAS, COMPLIANCE_CC_CARACTER (opción nueva, PL-5), PLANTILLA_NUM, LINEA_ESTADO.

### 12.2 Definidas por Axia Plataforma (v1.1; respuesta del 19/12/2026 a PL-5)
- TELETRABAJO_EMPRESA (COMP-TI 1.3 y 8.2): calculada, diccionario, sección 6.
- COMPLIANCE_TIC_CANALES (COMP-TI 3.1 y V14): configuración propia, por empresa; canales de mensajería institucional de toda la Empresa; diccionario, 13.3. TELE_CANALES queda solo para el contrato de teletrabajo.
- De Axia RH: REF_ART_51 y DEV_PERFIL_BORRADO_FECHA.

### 12.3 Nuevas (se piden a Axia Plataforma)
- **Del corte (VIII), ya pedidas en PL-5:** COMPLIANCE_TIC_VERSION, COMPLIANCE_TIC_FECHA, COMPLIANCE_TIC_RESPONSABLE, COMPLIANCE_TIC_AUTORIZA_REVISION_NOMBRE y _PUESTO, COMPLIANCE_TIC_AUTORIZA_SUPLENTE_NOMBRE y _PUESTO, COMPLIANCE_TIC_INCIDENTES_MEDIO, COMPLIANCE_TIC_USO_PERSONAL, COMPLIANCE_TIC_DISPOSITIVOS_PERSONALES, COMPLIANCE_TIC_REGLAS_DISPOSITIVOS, COMPLIANCE_TIC_IA_AUTORIZADAS, COMPLIANCE_TIC_CONTROLES, COMPLIANCE_TIC_REVISION_MESES, COMPLIANCE_TR_*, COMPLIANCE_TD_*, FIRMA_SELLO_EJECUTA.
- **De otra especificación de esta línea (v1.6):** COMPLIANCE_ORGANO_CONTACTO (ética, 2.1).
- **Nuevas de esta especificación:**

| Variable | Nivel | Tipo | Validación |
|---|---|---|---|
| COMPLIANCE_TIC_ACUSE | Evento, por persona y versión | Fecha y hora; versión; (v1.6) tipo: Firma · Constancia de negativa | Una por persona, versión y tipo (v1.6); con constancia, V22 |
| COMPLIANCE_TIC_ACUSE_VIGENTE | Calculada, por persona | Sí/No | 5.1 |
| COMPLIANCE_TIC_APARTADOS_CAMBIADOS | Evento, por versión | Lista de apartados | La llena el sistema al comparar versiones |
| COMPLIANCE_TIC_REVISION_FECHA | Configuración propia (empresa) | Fecha | ≤ hoy; «Sin cambios» o versión nueva |
| COMPLIANCE_TR_ESTADO | Evento, por orden | Catálogo 4.1 | Transiciones de 4.1 |
| COMPLIANCE_TR_TIPO, COMPLIANCE_TR_CASO | Evento, por orden | Preservación · Revisión · Consulta de registros (v1.6; se imprime «Consulta de registros de actividad») / a · b · c · d · e | V9 a V11 |
| COMPLIANCE_TR_ORDEN_ORIGEN | Evento, por orden | Folio COMP-TR | Orden de la que deriva: una preservación u otra en la que aparecieron otros hechos (v1.6) |
| COMPLIANCE_TIC_PRESERVACION_MESES (v1.6) | Configuración propia (empresa) | Entero, meses | De 6 a 24; 12 por omisión. Menos de 12, con advertencia: la mayoría de las acciones laborales prescribe en un año |
| COMPLIANCE_TR_ACUSE (v1.6) | Calculada, por orden | Texto: tipo, versión y fecha, o «Sin acuse vigente» | Se congela al firmar la parte B |
| COMPLIANCE_TR_FECHA_LIMITE (v1.6) | Evento, por orden | Fecha, opcional | V21 |
| COMPLIANCE_TR_RESGUARDO (v1.6) | Evento, por orden | Texto: dónde queda la copia preservada | Obligatorio con tipo Preservación |
| COMPLIANCE_TR_OTROS_HECHOS (v1.6) | Evento, por orden | Sí/No, con descripción y casilla de violencia, acoso, hostigamiento sexual o discriminación | Nunca se imprime; 2.2 |
| COMPLIANCE_TR_URGENTE, COMPLIANCE_TR_ELIMINACION_FECHA (v1.6) | Evento, por orden | Sí/No; fecha | Solo tipo Preservación; 2.7 |
| COMPLIANCE_TR_EXPEDIENTE | Evento, por orden | Folio del expediente disciplinario | Solo casos a, b, d |
| COMPLIANCE_TD_ESTADO | Evento, por autorización | Catálogo 4.2 | — |
| COMPLIANCE_TIC_INCIDENTE_* (FECHA, DESCRIPCION, HERRAMIENTA, DATOS_PERSONALES, CONTENCION, EVALUACION, EVALUACION_RAZONES, AVISO_TITULARES_FECHA, AVISO_TITULARES_MEDIO, AVISO_TITULARES_NUM, ESTADO) | Evento, por incidente | Varios | V18 |

---

## 13. Pendientes

1. Cotejo literal de la 2a./J. 17/2025 en el Semanario Judicial (corte, XI). El de la LFPDPPP se hizo el 25/12/2026 (v1.6).
2. Revisar la alerta de vulneraciones (2.5, paso 5) cuando se publique el reglamento de la LFPDPPP.
3. Cláusula de confidencialidad y encargo de datos para proveedores de TI (registro, pendientes).

Resueltos el 15/12/2026 (aprobación del usuario): acuse vigente sin firma nueva por cambios fuera de los apartados 3, 7, 9 y 10 (5.1); conservación de COMP-TD e incidentes (5.3); alerta de 2 días naturales; textos de 11.2.

---

## 14. Encargos que derivan de esta especificación (los escribe el Cerebro)

- **Axia Plataforma:** (a) funciones calculadas «Responsable de TI» y «Autoriza revisiones de TI» (sección 10); (b) variables nuevas de 12.3; (c) formulario de incidentes en el portal y pantalla 3.4; (d) regla de no cruce (V16) y filtro de criterios (V15); (e) carga del resultado de caso e) directo al expediente del folio con pérdida de acceso de quien carga (2.3, paso 4). Complementa PL-5 y PL-6.
- **Axia RH:** (a) botón «Vincular a expediente» y recepción de orden, constancia y resultado como pruebas (9.1); (b) línea del acta de devolución sobre el borrado del perfil (9.1); (c) evento de baja hacia esta línea. Complementa RH-6 a RH-9.
- **Axia NOMs:** (v1.1) atendido: la fila N037-21 toma evidencia de CMP-TI-01 y de COMPLIANCE_TIC_ACUSE_VIGENTE por persona, no de CMP-TI-02.
- **Axia CYA:** el curso de CYA-2 se repite en versión nueva solo si COMPLIANCE_TIC_APARTADOS_CAMBIADOS incluye 3, 7, 9 o 10.

---

## 15. Choques con lo ya especificado

| # | Choque | Propuesta |
|---|---|---|
| 15.1 | Carta responsiva, cuarta b), prohíbe todo uso personal; COMP-TI 3.2 permite el incidental (C6) | Encargo RH-6. Mientras no se atienda, el sistema avisa a Consultoría AEXIS al publicar COMP-TI con COMPLIANCE_TIC_USO_PERSONAL = Incidental |
| 15.2 | Usuarios 7.2: el expediente del folio es solo de AEXIS; la ruta e) requiere que el responsable de TI de la Empresa cargue un archivo en él | Carga ciega: el responsable de TI sube el archivo y pierde el acceso al guardar; no ve el expediente (2.3). Confirmar con Axia Plataforma |
| 15.3 | Paquete de contratación: el Anexo 3 acusa la «política de uso de tecnologías de la información» como documento, sin versión | Axia RH guarda la versión acusada (COMPLIANCE_TIC_ACUSE) para que cuente en 5.1 |

---

## 16. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Se intenta generar COMP-TI sin persona suplente | Bloqueo V1 |
| 2 | CORREO_AUDITORIA = No y se marca «Registro de actividad del correo» | Opción deshabilitada (V3) |
| 3 | Dispositivos «Con perfil de trabajo» sin «Gestión de dispositivos» | Bloqueo V4 |
| 4 | RH solicita revisión caso d) del correo de una persona que no ha firmado la política | Bloqueo V9 con TXT-TI-SINACUSE; ofrece preservación |
| 5 | La jefatura inmediata de la persona intenta firmar la parte B | Bloqueo V7 |
| 6 | La persona revisada es la persona facultada titular | Solo la suplente puede firmar (V8) |
| 7 | Ambas personas facultadas están impedidas y el representante legal es la persona revisada | Aviso a COMPLIANCE_ORGANO_CONTACTO; mientras no se registre al tercero, solo preservación o caso c) (v1.6) |
| 8 | Orden caso e) desde el expediente del folio | La persona facultada ve folio, persona, herramientas, periodo y criterios; no ve motivo; el resultado se carga al expediente; el responsable de TI pierde el acceso al guardar |
| 9 | Criterio de búsqueda «canal de denuncias» | Rechazo V15 con TXT-TI-PROTEGIDO |
| 10 | La persona señalada en un folio abierto solicita revisar el correo de quien denunció | Rechazo V16 sin explicación; aviso a la Unidad de Atención |
| 11 | Intento de agregar «teléfono personal» como herramienta | No existe la opción (V14) |
| 12 | Revisión caso b) ejecutada el viernes 18/12/2026 sin aviso | Alerta roja el lunes 21/12/2026 (día hábil siguiente) |
| 13 | Parte C sin valor de integridad | Bloqueo V13 |
| 14 | Persona con COMP-TD vigente causa baja con último día laborado el viernes 29/01/2027 | Tarea de borrado con límite 29/01/2027; línea en el acta de devolución al cumplirse |
| 15 | La Empresa cambia dispositivos a «No se permiten» con 3 autorizaciones vigentes | Las 3 pasan a Por retirar; tareas con 10 días naturales y aviso a cada persona |
| 16 | Incidente con datos personales «No sé» | Aviso el mismo día a la persona de datos; no se cierra sin evaluación (V18) |
| 17 | Vulneración evaluada «Sí» sin aviso a titulares en 2 días naturales | Alerta roja a la persona de datos y al Administrador |
| 18 | Versión nueva que solo cambia el nombre de la persona suplente | Las personas conservan COMPLIANCE_TIC_ACUSE_VIGENTE = Sí; CMP-TI-02 no baja; sí se publica la versión |
| 19 | Versión nueva que cambia el apartado 9 (control nuevo) | Todas pasan a acuse no vigente; firma nueva; Axia CYA programa el curso |
| 20 | Alta nueva con FIRMA_MODALIDAD = Electrónica | COMP-TI llega con el paquete; el Anexo 3 firmado cuenta como acuse de la versión vigente |
| 21 | Baja de una persona con NIVEL_ACCESO_INFO = Calificado | Sugerencia de preservación a las personas facultadas; no se crea la orden sola |
| 22 | Orden de revisión vinculada a un expediente disciplinario | Orden, constancia y resultado aparecen en el expediente de Axia RH para la audiencia |
| 23 | El Administrador de la Empresa consulta las órdenes | Ve las que solicitó y conteos; no ve órdenes de caso e) |
| 24 | COMP-TI publicada | Imprime responsables, controles y herramientas configurados; sin marca AEXIS ni Axia; Arial |
| 25 (v1.4) | COMPLIANCE_TIC_DISPOSITIVOS_PERSONALES = No se permiten y una persona firma un acuse y registra su entrada desde su teléfono | Se aceptan los dos, sin COMP-TD |
| 26 (v1.4) | REGISTRO_GEOLOC = No | COMP-TI 9.2 y COMP-RJ 8 no mencionan la ubicación del registro |
| 27 (v1.5) | REGISTRO_GEOLOC cambia con COMP-TI publicada | Borrador automático de COMP-TI y de COMP-RJ, con aviso; COMP-TI pide firma nueva |
| 28 (v1.6) | Persona se niega a firmar COMP-TI; constancia con dos testigos el 05/01/2027 | Acuse vigente desde el 05/01/2027, tipo «Constancia de negativa»; cuenta para CMP-TI-02; no se propone expediente por negarse |
| 29 (v1.6) | Orden de revisión, caso d), firmada el 08/01/2027 sobre la persona del caso 28 | Procede; COMP-TR imprime «Constancia de negativa, versión 2, 05/01/2027» |
| 30 (v1.6) | Constancia de negativa con un solo testigo | No se guarda (V22) |
| 31 (v1.6) | Consulta de registros de actividad de una persona, caso d), sin acuse vigente | Bloqueo V9 |
| 32 (v1.6) | El responsable de TI es la persona revisada | No aparece como ejecutor (V19); quien ordena designa a otra persona o a un proveedor |
| 33 (v1.6) | Caso e): la persona facultada niega porque «no conoce el motivo» | No se guarda (V20): solo admite «Falta un dato» o «Excede lo que permite la política» |
| 34 (v1.6) | En una revisión, caso d), aparecen indicios de acoso | Otros hechos = Sí con la casilla marcada; registro obligatorio en el canal; COMP-TR no lo imprime |
| 35 (v1.6) | El responsable de TI suspende un borrado automático a las 23:00 | Orden Solicitada, urgente; aviso inmediato a la persona facultada |
| 36 (v1.6) | La persona facultada niega la orden del caso 35 | Tarea de reactivar el borrado automático en 1 día hábil |
| 37 (v1.6) | Preservación ejecutada el 15/01/2027, sin asunto; 12 meses | Aviso el 16/12/2027; tarea de eliminar la copia el 15/01/2028; se conservan orden y constancia |
| 38 (v1.6) | COMP-TR de tipo Preservación | Imprime el lugar de resguardo; no imprime criterios, entrega, apartados ni aviso |
| 39 (v1.6) | COMP-TR de caso e) | Imprime el folio sin motivo, la declaración propia del caso y que el aviso lo decide quien investiga |
| 40 (v1.6) | TELETRABAJO_EMPRESA = No y REGISTRO_GEOLOC = No | COMP-TI 8.2 empieza con «La Empresa no usa la cámara…»; el Anexo 2 no lista la NOM-037 ni las políticas de teletrabajo y de registro de jornada |

---

## 17. Qué puede cambiar cada cliente (tabla de marcas; aprobada el 22/12/2026; ajustes de la v1.6, el 26/12/2026)

Rige `Cambios del cliente a las políticas - Regla común.md`. COMP-TI entra al primer grupo (opciones, agregar, cambiar y quitar). COMP-TR y COMP-TD, solo opciones. El motivo completa la frase «Este punto no se puede cambiar porque…». Las letras después del guion dividen un numeral en frases. Las claves «TI-2.1» no son los módulos de capacitación TI-1 y TI-2.

Las reglas de uso y de seguridad se pueden adaptar. Los límites de la revisión (apartados 9 a 11) no, porque de ellos depende que lo encontrado sirva como prueba.

| Clave | Contenido | Marca | Motivo en pantalla, variable o nota |
|---|---|---|---|
| TI-1.1 a TI-1.3 | Objeto, alcance y relación con otros documentos | Fijo | explican cómo se relaciona esta política con el Reglamento y el contrato |
| TI-1.4 | Definiciones | Fijo | de ellas depende qué se puede revisar y qué no |
| TI-2.1 | Responsable de tecnologías | Con opciones | COMPLIANCE_TIC_RESPONSABLE |
| TI-2.2 | Quién puede ordenar una revisión | Con opciones | COMPLIANCE_TIC_AUTORIZA_REVISION_* y _SUPLENTE_*. Siempre dos personas (V2) |
| TI-2.3 | Contacto de datos personales | Fijo | es el de su aviso de privacidad. Se cambia en ese aviso |
| TI-2.4 | Reglas técnicas | Fijo | las obligaciones solo pueden estar en una política con acuse |
| TI-3.1-a | Correo y mensajería, solo para el trabajo | Fijo | de esta regla depende que la Empresa pueda revisarlos |
| TI-3.1-b | Cuáles son los canales | Con opciones | COMPLIANCE_TIC_CANALES |
| TI-3.2-a | Uso personal de los equipos | Con opciones | COMPLIANCE_TIC_USO_PERSONAL |
| TI-3.2-b | Uso breve y en las pausas; sin guardar archivos personales | **Modificable** | Se puede precisar, por ejemplo, con sitios o momentos |
| TI-3.2-c | Nunca por el correo ni la mensajería institucional | Fijo | de esta regla depende que la Empresa pueda revisarlos |
| TI-3.2-d | Contenidos y actividades no permitidos | Fijo | evita contenidos ilícitos o que afecten a otras personas. Se pueden agregar otros |
| TI-3.2-e | Uso excesivo; los controles siguen activos | Fijo | aplica el Reglamento y avisa a la persona de los controles |
| TI-3.3-a | Programas, configuración y equipos ajenos | **Modificable** | Se puede exceptuar a puestos técnicos. Quitarlo procede con advertencia: aumenta el riesgo de un incidente |
| TI-3.3-b | Software con licencia | Fijo | usar programas sin licencia es ilegal |
| TI-3.4 | Acoso y discriminación | Fijo | la Ley los prohíbe |
| TI-4.1-a | Credenciales personales e intransferibles | Fijo | así lo pide el Reglamento |
| TI-4.1-b | Segundo factor, bloqueo de sesión y aviso | **Modificable** | — |
| TI-4.2 | Correo institucional en servicios personales | Fijo | el correo es solo para el trabajo |
| TI-5.1 | Acceso solo a lo necesario | Fijo | la ley de datos personales limita el acceso |
| TI-5.2 | Dónde se guarda y a quién se envía | Fijo | aplica la carta responsiva y la asignación de correo |
| TI-5.3 | Datos personales | Fijo | lo pide la ley de datos personales |
| TI-5.4-a | Documentos impresos | **Modificable** | Se puede precisar. Quitar la destrucción segura procede con advertencia |
| TI-5.4-b | Borrado de información digital | Fijo | evita perder información que la Empresa debe conservar |
| TI-5.5 | Lo que no infringe la política | Fijo | protege derechos de la persona |
| TI-6.1 | Herramientas autorizadas | Con opciones | COMPLIANCE_TIC_IA_AUTORIZADAS |
| TI-6.2-a | Datos sensibles y decisiones sobre personas | Fijo | protege datos personales y evita decisiones automáticas |
| TI-6.2-b | Revisar el resultado antes de usarlo | **Modificable** | Quitarlo procede con advertencia: estas herramientas pueden dar datos falsos |
| TI-6.3 | Cómo se pide otra herramienta | **Modificable** | Puede señalar otro procedimiento |
| TI-7.1 | Nadie está obligado a usar sus dispositivos | Fijo | la Empresa debe dar las herramientas de trabajo |
| TI-7.2-a | Autorización escrita y voluntaria | Fijo | es la prueba del consentimiento |
| TI-7.2-b | Modalidad de acceso | Con opciones | COMPLIANCE_TIC_DISPOSITIVOS_PERSONALES. «No se permiten» omite 7.2 a 7.4 y ajusta el 7.1. El 7.6 no cambia (v1.4) |
| TI-7.3, TI-7.4 | Retirar la autorización; mensajería personal | Fijo | protegen la vida privada de la persona |
| TI-7.5-a | Teléfono personal durante la jornada | Con opciones | COMPLIANCE_TIC_REGLAS_DISPOSITIVOS |
| TI-7.5-b | Emergencias y responsabilidades familiares | Fijo | impedirlo afectaría sobre todo a quienes cuidan de otras personas |
| TI-7.6 (v1.4) | Portal, canal y registro de jornada desde un dispositivo propio | Fijo | de eso dependen los acuses y el registro de jornada, y siempre es voluntario |
| TI-8.1-a | Conexión segura | **Modificable** | Quitarla procede con advertencia: expone la información en redes públicas |
| TI-8.1-b | Pantalla, uso por otras personas e impresión | **Modificable** | — |
| TI-8.1-c | Reglas de seguridad del cliente | **Modificable** | Quitarla procede con advertencia si algún contrato con clientes lo exige |
| TI-8.2 | Cámara y micrófono | Fijo | la Ley limita su uso |
| TI-9.1 | Controles automáticos | Con opciones | COMPLIANCE_TIC_CONTROLES. Se declara solo lo que existe. El registro de correo se cambia en Axia RH (CORREO_AUDITORIA y CORREO_RETENCION_MESES) |
| TI-9.2-a | Lo que la Empresa no hace | Fijo | protege la vida privada de la persona |
| TI-9.2-b (v1.4) | Ubicación del registro de jornada | Con opciones | REGISTRO_GEOLOC, en Axia RH; con No, se omite la frase |
| TI-9.3 | Una alerta no es una sanción | Fijo | las faltas solo se regulan en el Reglamento |
| TI-9.4 | Avisar un control nuevo | Fijo | lo que registre un control que no se avisó puede no valer como prueba |
| TI-9.5 (v1.6) | Consultar los registros de una persona pide una orden | Fijo | sin ese límite, lo que se encuentre puede no valer como prueba |
| TI-10.1 a TI-10.11 (v1.6) | Revisión del contenido | Fijo | sin esos límites, lo que se encuentre puede no valer como prueba |
| TI-11.1, TI-11.2-a (v1.6) | Preservación | Fijo | separa guardar de leer, que tienen reglas distintas |
| TI-11.2-b (v1.6) | Cuándo se elimina una copia sin asunto | Con opciones | COMPLIANCE_TIC_PRESERVACION_MESES |
| TI-12.1-a | Reportar de inmediato, sin borrar rastros | Fijo | permite contener el incidente a tiempo |
| TI-12.1-b | Por dónde se reporta | Con opciones | COMPLIANCE_TIC_INCIDENTES_MEDIO |
| TI-12.2, TI-12.3 | Atención del incidente; reportar no se sanciona | Fijo | la ley pide avisar las vulneraciones y la regla protege a quien reporta |
| TI-13 | Requerimientos de autoridad | Fijo | limita lo que se entrega a lo que pide la autoridad |
| TI-14.1, TI-14.2 | Cumplimiento | Fijo | las faltas solo se regulan en el Reglamento |
| TI-15.1-a | Capacitación al ingreso y con cambios relevantes | Fijo | es la prueba de que la persona conocía las reglas |
| TI-15.1-b | Capacitación anual | **Modificable** | Parámetro (abajo). Quitarla procede con advertencia. La capacitación de teletrabajo no cambia: la exige su norma |
| TI-15.2 | Publicación, firma y negativa a firmar (v1.6) | Fijo | sin el acuse la política no se puede exigir |
| TI-15.3-a | Cada cuánto se revisa | Con opciones | COMPLIANCE_TIC_REVISION_MESES |
| TI-15.3-b | Otras causas de revisión; sugerencias | Fijo | la política debe coincidir con la ley y con los controles activos |

**El texto y el sistema deben decir lo mismo.** Un solo numeral tiene parámetro. Consultoría lo ajusta al incorporar el cambio y Axia CYA lo lee para el curso:

| Clave | Variable | Parámetro | Valor base | Valores admitidos |
|---|---|---|---|---|
| TI-15.1-b | COMPLIANCE_TIC_AJUSTES | Meses entre capacitaciones | 12 | 12 · 24 · Sin repetición (con advertencia) |

Los demás numerales modificables no tienen efecto en el sistema.

**Notas para el generador.**
- Remisiones internas (v1.6): 2.1 → 10; 2.2 → 10, 11 y 10.2; 3.2 → 9; 5.5 → 2.3; 7.1 y 7.2 → 7.6; 9.2 → 8.2; 9.3 y 9.5 → 10; 10.2 → 2.2 y 11.1; 10.3 y 10.9 → 10.1 y 2.2; 10.7 → 10.11; 11.1 → 2.2; 11.2 → 10; 13 → 10.8; 15.2 → 3, 7, 9 y 10. Ninguna apunta a un numeral modificable.
- Si la petición agrega un control, una cámara o un registro de actividad, se captura primero en COMPLIANCE_TIC_CONTROLES y se revisa el aviso de privacidad (pregunta 6).
- **Firma nueva** (5.1): si cambian los apartados 3, 7, 9 o 10, y siempre que la regla nueva imponga una obligación.
- El apartado final «Reglas propias de la Empresa» va después del 15 y antes de la firma.

**Peticiones de prueba.**

| Petición | Resultado |
|---|---|
| «Prohibir todo uso personal del equipo» | Ya existe la opción; sin revisión |
| «Que sistemas pueda instalar programas sin pedir permiso» | Procede (TI-3.3-a) |
| «Que la jefatura pueda revisar el correo de su equipo» | No procede (TI-10.2): lo encontrado podría no valer como prueba |
| «Revisar el WhatsApp personal cuando haya sospecha» | No procede (TI-7.4): son comunicaciones privadas |
| «Contraseñas de 14 caracteres cada 90 días» | No requiere cambio: es una regla técnica (2.4) que publica el responsable de tecnologías |
| «Prohibir el celular en toda la jornada, sin excepciones» | No procede sin las excepciones de emergencia y familiares (TI-7.5-b). Alternativa: la opción del 7.5 y las áreas prohibidas por seguridad |
| «Grabar la pantalla del personal de atención a clientes» | No procede (TI-9.2-a) |

---

## Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué texto activa |
|---|---|---|---|---|
| COMPLIANCE_TIC_ACUSE, COMPLIANCE_TIC_ACUSE_VIGENTE | Evento / calculada (persona) | Fecha, versión y tipo (v1.6) / Sí-No | 5.1; V22 | Ninguno impreso; V9 y CMP-TI-02 |
| COMPLIANCE_TIC_APARTADOS_CAMBIADOS | Evento (versión) | Lista | Calculada al comparar versiones | Ninguno; 5.1 y Axia CYA |
| COMPLIANCE_TIC_REVISION_FECHA | Configuración propia (empresa) | Fecha | ≤ hoy | CMP-TI-05 |
| COMPLIANCE_TR_ESTADO, _TIPO, _CASO, _ORDEN_ORIGEN, _EXPEDIENTE | Evento (orden) | Catálogos / folios | 4.1; V8 a V11 | COMP-TR |
| COMPLIANCE_TD_ESTADO | Evento (autorización) | Catálogo | 4.2 | COMP-TD; tareas de borrado |
| COMPLIANCE_TIC_INCIDENTE_* | Evento (incidente) | Varios | V18 | TXT-TI-INCIDENTE; alertas de 7 |
| Funciones «Responsable de TI» y «Autoriza revisiones de TI» | Calculadas (usuario) | — | COMP-CC vigente | Accesos de 10 |
| COMPLIANCE_TIC_AJUSTES (v1.3) | Configuración propia (empresa), solo Consultoría | Tabla: clave del numeral y valor | Lista cerrada de 17; cambia solo con un cambio aceptado | COMP-TI 15.1; la vigencia del curso en Axia CYA |
| COMPLIANCE_TIC_PRESERVACION_MESES (v1.6) | Configuración propia (empresa) | Entero | 6 a 24; 12 por omisión | COMP-TI 11.2; tarea de eliminación |
| COMPLIANCE_TR_TIPO (v1.6) | Evento (orden) | Agrega «Consulta de registros» | V9 a V13 | COMP-TR, partes A y C |
| COMPLIANCE_TR_ACUSE (v1.6) | Calculada (orden) | Texto | 5.1 | COMP-TR, parte A |
| COMPLIANCE_TR_FECHA_LIMITE, COMPLIANCE_TR_RESGUARDO (v1.6) | Evento (orden) | Fecha; texto | V21; V13 | COMP-TR, partes A y C |
| COMPLIANCE_TR_OTROS_HECHOS, COMPLIANCE_TR_URGENTE, COMPLIANCE_TR_ELIMINACION_FECHA (v1.6) | Evento (orden) | Sí/No con texto; Sí/No; fecha | 2.2; 2.7 | Ninguno impreso |
