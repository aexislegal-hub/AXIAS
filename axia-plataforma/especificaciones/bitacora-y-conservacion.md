# AXIA PLATAFORMA — Bitácora general y conservación de documentos

Especificación para programación · versión 1.14 · 27/12/2026 · Cerebro de Axia Plataforma. Aprobaciones provisionales hasta la revisión final del usuario.

**Cambios de la v1.14 (27/12/2026, encargos de Axia RH y Axia NOMs):** cierre fiscal (4.1 y 4.3), constancia NOM035-NA y mensajes a Recursos Humanos (4.3).

**Cambios de la v1.13 (27/12/2026, PL-47 a PL-64 de Axia Compliance):** conservación de COMP-CN, COMP-PO-035 y copias preservadas, e inicio del plazo de los viáticos (4.3).

**Cambios de la v1.12 (23/12/2026, PL-43):** queda definitiva la conservación de las peticiones de cambio no incorporadas (4.3).

**Cambios de la v1.11 (23/12/2026, encargos PL-25 a PL-32 de Axia Compliance):** filas de sus especificaciones y supresión de los datos del GPS (4.3).

**Cambios de la v1.10 (22/12/2026, encargo PL-24 de Axia Compliance):** filas de trabajo flexible (4.3).

**Cambios de la v1.9 (22/12/2026, encargos PL-22 y PL-23 de Axia Compliance):** filas de cambios a las políticas y de puertas abiertas (4.3).

**Cambios de la v1.8 (22/12/2026, encargos PL-17 a PL-21 de Axia Compliance):** filas de vestimenta, fatiga, vehículos y viáticos (4.3).

**Cambios de la v1.7 (21/12/2026, encargo de Axia RH):** fila 24 de Axia RH, cuadro general de antigüedades (4.3).

**Cambios de la v1.6 (21/12/2026):** una línea puede proponer una retención al registrar una diligencia (5.4); filas C1 a C11 de Axia REPSE; COMP-CN (4.3).

**Cambios de la v1.5 (19/12/2026):** filas de las políticas de Axia Compliance; filas de Axia REPSE; autodiagnósticos de AEXIS para prospectos (4.3).

**Cambios de la v1.4 (14/12/2026):** acta de cierre, entrega para la defensa y carta compromiso en la fila de Axia Compliance (4.3).

**Cambios de la v1.3 (13/12/2026):** fila de Axia Compliance para los expedientes de denuncia (4.3).

**Cambios de la v1.2 (09/12/2026, revisión de la corrida 4):**
- estado «Anonimizado» (5.1; A1.2);
- la anonimización la ejecuta también el módulo dueño de los datos (5.5; N4.5);
- registro retroactivo de los documentos generados antes de la corrida 4 (3.1; N1.1).

**Cambios de la v1.1 (07/12/2026):**
- carga de las filas de Axia RH (23) y de Axia CYA (15);
- eventos de inicio calculados, piso mínimo y fila que remite a otra (4.1).

**Origen y fuentes:**
- alcance de Axia Plataforma (decisión del usuario del 02/12/2026: bitácora general y mecanismo de conservación);
- corte de «Usuarios y perfiles», sección 4, punto 13 (eventos de la bitácora), y decisiones 31, 34, 36 y 51 (bitácora inalterable de accesos a datos sensibles);
- firma electrónica v1.5, secciones 6 a 8 y pendiente «plazo de conservación de documentos firmados, evidencias, videos y designaciones»;
- registro de Axia RH, 5.6 (tabla de conservación en construcción), y los plazos de conservación que ya fijan las líneas (CONSERVACION_CSH, CONSERVACION_NOM030, NOM035_CONSERVACION_ANOS, CONSERVACION_NOM017, CMPCA_ANIOS_CONSERVACION, PAGO_CONSERVACION_ANIOS, REGISTRO_CONSERVACION_ANIOS, ANIOS_CONSERVACION_DISCIPLINARIOS y demás);
- bitácoras particulares ya especificadas: CAL_BITACORA, NOTIF_ENVIO, PAC_RESUMEN_GENERADO, NOM035_BITACORA_ACCESOS, CSH_PROG_BITACORA y la bitácora de firma.

---

## 0. Qué es

Dos funciones ligadas:
1. **Bitácora general:** un solo registro, que nadie puede modificar, de quién hizo qué, cuándo y sobre qué, en todas las líneas. Las bitácoras particulares (firma, calendario, envíos, accesos de la NOM-035) son vistas filtradas de esta, con la misma protección.
2. **Conservación:** cuánto tiempo se guarda cada documento y dato, qué pasa al cumplirse el plazo y cómo se acredita que lo conservado no cambió.

La plataforma pone el mecanismo; **cada línea fija los plazos de sus documentos** (alcance del 02/12/2026).

---

## 1. Diagnóstico jurídico

| Tema | Hallazgo | Tipo |
|---|---|---|
| Carga de la prueba | La Empresa debe conservar y exhibir en juicio contratos, nóminas o recibos, controles de asistencia y comprobantes de pagos (LFT 804). Si no los exhibe, se presumen ciertos los hechos de la demanda (LFT 805). Perder un documento antes de tiempo es perder un juicio | Obligación legal |
| Plazos laborales mínimos | LFT 804, último párrafo: contratos, mientras dure la relación y un año después; nóminas o recibos, controles de asistencia y comprobantes de pago, durante el último año y un año después de terminada la relación | Obligación legal |
| Otros plazos | Hay plazos más largos en materia fiscal y de seguridad social para nóminas y comprobantes, y en el Código de Comercio para mensajes de datos de contratos de comerciantes (art. 49: diez años). El plazo de cada documento lo fija su línea con su fuente. Rige el más largo que le aplique | Obligación legal (por línea) |
| Valor probatorio de lo digital | El perito del art. 836-D LFT determina si el documento está íntegro e inalterado desde que se generó. La fuerza probatoria se valora por la fiabilidad del método de generación, archivo y conservación (Código de Comercio, art. 1298-A). Esto exige huellas, bitácora inalterable y, donde se contrate, constancia NOM-151 | Hallazgo |
| Datos personales | Los datos se tratan solo el tiempo necesario para sus finalidades; los sensibles, el mínimo indispensable (LFPDPPP, art. 12). Cumplido el plazo, no se conservan sin motivo. El procedimiento detallado de bloqueo y supresión se ajusta cuando se verifique el reglamento de la LFPDPPP 2025 (pendiente de vigilancia normativa) | Obligación legal |
| Borrado y litigio | Borrar un documento mientras hay un juicio, una inspección o una solicitud de derechos en curso puede leerse como destrucción de prueba. Por eso existe la retención por litigio (5.4), que suspende cualquier eliminación | Recomendación |

---

## 2. Bitácora general

### 2.1 Qué se registra
Todo evento que crea, cambia, aprueba, firma, envía, descarga, consulta un dato sensible o cambia un permiso. Lista mínima (corte de usuarios, punto 13, y funciones posteriores):

| Grupo | Eventos |
|---|---|
| Accesos | Entradas (con contraseña o código de un solo uso), fallos, bloqueos, recuperaciones de acceso, sesiones revocadas, dispositivos revocados (componentes de campo, 1.3) |
| Usuarios y permisos | Alta, cambio y baja de usuarios, perfiles, funciones y designaciones, con antes y después; cambios de DATOS_SENSIBLES_ACCESO; accesos periciales y usuarios temporales |
| Acciones de AEXIS | Toda acción de Administración AEXIS y de Consultoría, con su perfil |
| Empresa | Cambios de la configuración y del organigrama, con versión; estado de cada línea (activación, suspensión, reactivación, cancelación); exportaciones |
| Documentos | Generación, versión, vista previa con «BORRADOR», aprobación interna (reglas 4.13), envío a firma y cada evento de firma (firma v1.5, 7), puesta a disposición, confirmación y cada consulta de la Persona Trabajadora, descargas, «Descargar todos», expedientes para inspección, anulación |
| Plantillas | Cada carga de plantilla: versión, motivo, revisión de origen y quién la cargó |
| Contador y externos | Envíos, aprobaciones, observaciones y uso de enlaces de un solo uso |
| Entrevista inicial | Confirmaciones del cliente y validaciones u observaciones de Consultoría |
| Bandeja | Llegada, atención y reasignación de pendientes |
| Muro | Publicaciones, comentarios ocultos y fotos retiradas |
| Funciones comunes | Calendario (CAL_BITACORA), plan anual (cambios de mes y PAC_RESUMEN_GENERADO), notificaciones (NOTIF_ENVIO), campo (capturas, sincronizaciones, fotos difuminadas, confirmaciones de extracción y validaciones de traducción) |
| Datos sensibles | **Cada consulta**, aunque no cambie nada (decisión 51) |
| Conservación | Vencimientos, retenciones por litigio, bloqueos, eliminaciones y verificaciones de integridad (sección 5) |

### 2.2 Qué contiene cada registro (BIT_EVENTO)
- **Quién:** usuario, perfil o función con que actuó, empresa; o «Sistema»; o el externo (correo o enlace).
- **Cuándo:** fecha y hora del servidor, con zona horaria. En capturas sin conexión, también la del dispositivo.
- **Qué:** tipo de evento (catálogo BIT_TIPO), línea y módulo, objeto (documento con DOC_FOLIO, persona, registro), valor anterior y nuevo cuando hay cambio.
- **Desde dónde:** dirección IP y tipo de dispositivo o navegador. No se guarda ubicación.
- **Motivo,** cuando el flujo lo pide.
- **Huella** del registro y huella del registro anterior (cadena, 2.3).

**Nunca contiene el dato sensible.** Registra «consultó la valoración de [persona]», no la valoración. Tampoco contiene contraseñas, códigos ni el contenido de enlaces de un solo uso.

### 2.3 Por qué no se puede alterar
1. **Solo se agrega.** Ningún usuario, ni Administración AEXIS ni el equipo técnico desde la aplicación, puede editar o borrar un registro. Un error se corrige con un registro nuevo que remite al anterior.
2. **Cadena de huellas.** Cada registro guarda la huella SHA-256 de su contenido junto con la del registro anterior. Cambiar o quitar uno rompe la cadena y se nota.
3. **Sello diario.** Cada día se sella la huella del último registro:
   - con constancia NOM-151 si NOM151_SERVICIO = Sí (una constancia por día para toda la plataforma, no por documento);
   - si no, con un sello de tiempo de un tercero.

   Con eso se puede probar que la bitácora de ese día existía así en esa fecha (BIT_SELLO_DIARIO).
4. **Verificación.** Una tarea semanal recorre la cadena. Si encuentra una ruptura, avisa solo a Administración AEXIS (reglas 2.2) y lo registra.

### 2.4 Quién la consulta
| Perfil | Ve |
|---|---|
| Administración AEXIS y Consultoría | Toda la de sus clientes |
| Administrador de la Empresa | Toda la de su empresa, **salvo** los registros sobre datos que él no puede ver: datos individuales de la NOM-035 (solo AEXIS y el contacto de canalización), expedientes de denuncia (solo AEXIS) y datos sensibles si no está en la lista |
| RH | No ve la bitácora general (matriz 5); ve la bitácora de cada documento en su módulo |
| Persona Trabajadora | Nada de la bitácora general; en su portal ve sus propias consultas y confirmaciones de cada documento |
| Perito (acceso pericial) | Solo la de los documentos ofrecidos (decisión 36) |

- Filtros: fechas, usuario, línea, módulo, tipo de evento, persona o documento.
- **Exportación:** Administración AEXIS, Consultoría y el Administrador de la Empresa pueden exportar un tramo filtrado (PDF legible más archivo de datos). La exportación incluye las huellas y los sellos diarios del tramo para verificar la cadena. Cada exportación queda registrada.

### 2.5 Cuánto se conserva la bitácora
- **Registros sobre un documento o un dato:** lo mismo que ese documento o dato, y nunca menos que el registro de su eliminación (5.5).
- **Registros de acceso y seguridad que no tocan un documento:** BIT_SEGURIDAD_MESES (24 por omisión).
- **Consultas de datos sensibles:** lo mismo que el dato consultado.
- Al vencer, los registros no se borran uno por uno, porque eso rompería la cadena: se cierran por tramo con un sello y el tramo vencido se elimina completo. Queda la huella del tramo eliminado y su acta (5.5).

---

## 3. Huellas y verificación de integridad de los documentos

- Todo archivo que la plataforma genera o recibe (PDF, fotografía, archivo cargado, expediente) guarda su huella SHA-256 al guardarse. Los documentos firmados guardan además la de su PDF final (firma v1.5).
- **Verificación periódica (CONS_VERIFICACION):** cada mes una tarea recalcula la huella de los archivos guardados y la compara.
  - Si coincide, registra «verificado».
  - Si no, avisa a Administración AEXIS, marca el archivo como «Integridad por revisar» y recupera la copia de respaldo íntegra. El incidente queda en bitácora.
- **Documentos anteriores al registro (09/12/2026, N1.1):** lo que Axia RH y Axia NOMs generaron antes de la corrida 4 entra al registro con una migración. Se calcula la huella del archivo guardado (con la nota «huella calculada el [fecha de la migración]»), se le asigna su fila de conservación por tipo de documento y se registra el evento «Registro retroactivo» en la bitácora. No se imprime un folio nuevo en documentos ya emitidos: si no tenían DOC_FOLIO, se les asigna uno interno marcado «asignado en migración», que no cambia el PDF.
- **Verificar un archivo externo:** pantalla «Verificar un documento». Se sube un PDF y la plataforma dice si su huella coincide con un documento conservado, con su folio, fecha y estado. Sirve para cotejar una copia en una inspección o un juicio sin abrir el expediente.
- **Constancia NOM-151 de documentos firmados:** cuando existe (firma v1.5), se conserva con el documento, en el paquete probatorio y en los expedientes.

---

## 4. Tabla única de conservación

### 4.1 Qué es
Una tabla global con vigencia (diccionario, sección 5), TABLA_CONSERVACION, que administra Administración AEXIS y que llenan las líneas. Una fila por tipo de documento o dato:

| Columna | Ejemplo |
|---|---|
| Línea y tipo de documento o dato (por DOC_FOLIO_TIPO o clave del módulo) | Axia RH · Contrato individual |
| Plazo y unidad | 1 año |
| Evento de inicio | Terminación de la relación (BAJA_FECHA); fecha del documento; un evento calculado, como el **cierre fiscal** (regla de Axia RH, 27/12/2026: la fecha más tardía entre el 30 de abril del año siguiente al ejercicio (si es viernes o inhábil, el siguiente día hábil; CFF, art. 12) y la presentación de la declaración anual, si consta en el kit de PTU (FECHA_PRESENTACION; con complementarias, la última)). Aplica a todas las filas de régimen fiscal, no solo a los pagos. Si se carga después una declaración posterior, el plazo se recalcula; nunca se acorta |
| Piso | Nunca termina antes de N años después de otro evento (por ejemplo, un año después de BAJA_FECHA, LFT 804) |
| Remite a | «Igual que la fila N de otra línea»: el documento sigue el plazo y el evento de esa fila (por ejemplo, el F-2 y el GC-5 de Axia CYA siguen la fila 7 de Axia RH, documentos de la terminación) |
| Fuente | LFT 804, fr. I |
| Variable de la línea, si ya existe | PAGO_CONSERVACION_ANIOS |
| Quién conserva | La Empresa en la plataforma; un tercero (por ejemplo, el expediente clínico, el servicio médico) |
| Acción al cumplirse | Revisar y eliminar · Anonimizar (cifras sin datos de persona) · Conservar mientras exista la empresa (por ejemplo, actas de comisiones vigentes) |
| Evidencias que siguen al documento | Hoja de evidencias, bitácora de firma, video de verificación, constancia NOM-151, puesta a disposición |

### 4.2 Reglas
1. **El plazo lo fija la línea** y lo registra en su especificación; la plataforma lo carga en la tabla sin cambiarlo. Si un documento tiene varias fuentes, la línea pone la más larga.
2. **Las evidencias siguen al documento:** hoja de evidencias, bitácora de firma, video y resultados de la verificación de identidad, constancia NOM-151, puesta a disposición y consultas se conservan lo mismo que el documento al que prueban (firma v1.5, 8; resuelve su pendiente de conservación).
3. **Designaciones** (firmantes de RH, responsables de NOMs, integrantes de comisiones): lo que fije la línea, contado desde que dejan de estar vigentes. Nunca menos que el documento más largo que se firmó con esa designación, porque la prueba la necesita.
4. **Documentos sin fila en la tabla:** se conservan sin plazo y aparecen a Administración AEXIS en «Tipos de documento sin plazo de conservación». Nunca se eliminan por omisión.
5. Las cifras no van en los textos de los documentos; el sistema lee la tabla vigente (instrucciones del proyecto, 10).

### 4.3 Carga inicial
| Línea | Lo que ya existe | Lo que falta |
|---|---|---|
| Axia RH | **24 filas** (archivo v1.2; la 24, cuadro general de antigüedades, 21/12/2026; cierre fiscal, 27/12/2026) en `axia-rh/especificaciones/parametros/conservacion-axia-rh.md`, sección 3 (regímenes laboral, nómina y fiscal con cierre fiscal, y probatorio) | Se cargan sin cambio (encargos de Axia RH del 07 y 21/12/2026, atendidos) |
| Axia NOMs | CONSERVACION_CSH, CONSERVACION_NOM030, NOM035_CONSERVACION_ANOS, CONSERVACION_NOM017, CONSERVACION_NOM017_VISITANTES, CONSERVACION_NOM017_ENTREGA_CAP y las columnas «Conservación» de sus catálogos de documentos | Se cargan de sus especificaciones; no requiere encargo. (27/12/2026) La constancia NOM035-NA, lo mismo que NOM035_VALORACION, con o sin Axia NOMs |
| Axia CYA | **15 filas** en `axia-cya/especificaciones/Plan anual y conservación - Axia CYA.md`, sección 2.3 (aprobadas por el usuario el 07/12/2026) | Se cargan sin cambio. CMCAP_ANIOS_CONSERVACION queda como alias de CMPCA_ANIOS_CONSERVACION |
| Axia Compliance | Expediente de denuncia: COMPLIANCE_ANIOS_CONSERVACION_DENUNCIAS años desde el cierre (5 por omisión, decisión del usuario del 13/12/2026), nunca menos que ANIOS_CONSERVACION_DISCIPLINARIOS; acceso mínimo y bitácora de cada consulta. El informe y el paquete que recibe la Empresa siguen la fila del expediente disciplinario de Axia RH. El acta de cierre del subcomité y la constancia de la entrega de pruebas para la defensa forman parte del expediente de denuncia (14/12/2026). Carta compromiso: mientras la persona tenga la función y COMPLIANCE_ANIOS_CONSERVACION_DENUNCIAS años más, porque acredita la obligación de reserva de quien conoció cada caso (provisional; lo confirma Axia Compliance) | **19/12/2026:** se cargan las filas de conservación de cada especificación de Axia Compliance: TI (corte, VIII, regla 8), exámenes y alcohol y drogas (COMP-ES y COMP-EA con la fila 19 de Axia RH, o con el expediente disciplinario si se integran a él), trabajo híbrido (COMP-HS, COMP-HR y sus eventos con el expediente laboral de Axia RH, 5.6), integridad y anticorrupción (sus cinco registros, COMPLIANCE_ANIOS_CONSERVACION_INTEGRIDAD, mínimo 7 años y nunca menos que ANIOS_CONSERVACION_DISCIPLINARIOS) y registro de jornada (5.5). COMP-CN: ver el 27/12/2026. **22/12/2026:** registro de orientación de vestimenta, COMPLIANCE_VS_MESES_ORIENTACION meses, fuera del expediente disciplinario; avisos y excepciones de fatiga, COMPLIANCE_PF_MESES_REGISTRO meses, y los ligados a un accidente, con su expediente; registros de vehículos, COMPLIANCE_VH_MESES_REGISTRO meses; datos del GPS, COMPLIANCE_VH_GPS_DIAS días: la supresión automática aplica solo a los archivos cargados sin caso; los que guarda el proveedor los elimina él, y la Empresa lo confirma cada seis meses (COMPLIANCE_VH_GPS_ELIMINACION_FECHA; 23/12/2026); lo ligado a una reclamación o un procedimiento, hasta que concluya (retención, 5.4); COMP-VC y sus comprobantes, PAGO_CONSERVACION_ANIOS. Peticiones de cambio a una política y constancia de la advertencia: lo mismo que la versión de la política en que entró el cambio; las que no se incorporaron, lo mismo que la versión vigente cuando se resolvieron (definitivo; lo confirmó Axia Compliance el 23/12/2026). Registro de puertas abiertas: COMPLIANCE_PA_MESES_REGISTRO meses desde la respuesta. Trabajo flexible: COMP-TS, vigente o terminado, con la fila de las modificaciones de condiciones de Axia RH; consultas, encuesta anual y avisos de emergencia, 1 año (mínimo de la NOM-035, 10.4). **23/12/2026:** se cargan las filas de cada especificación, que mandan sobre lo anterior: vestimenta (5.5), vehículos (5.8), viáticos (5.9), fatiga (5.6), investigación (5.7), puertas abiertas (5.6) y trabajo flexible (5.6). Lo que conviene cuidar al programarlas: (a) los tres datos de un reporte interno sin apoyo ni vínculo se eliminan de la bandeja de la Unidad de Atención al cerrar el caso, y un caso archivado se conserva COMPLIANCE_ANIOS_CONSERVACION_DENUNCIAS años; (b) las respuestas no aceptadas sobre habitación compartida se eliminan al autorizar el viaje; (c) las peticiones de conversación, a los 30 días naturales de su cierre, y un asunto vencido no se elimina hasta responderse; (d) COMPLIANCE_TS_ORIGEN se borra al año sin borrar el acuerdo, y un COMP-TS negado, cancelado o caducado se conserva 1 año; (e) la consulta anual, 1 año y hasta que se comunique la siguiente. **27/12/2026:** (a) **COMP-CN:** hoja o contrato y registro de medidas sin nombres, COMPLIANCE_CN_ANIOS_CONSERVACION (10 años; Código de Comercio, art. 49) desde CT_FIN de los últimos trabajos que cubre; los nombres del registro y la hoja que no se firmó, CONSERVACION_NOM017 desde CT_FIN; si está en el expediente del Proveedor de Axia REPSE, el plazo mayor. (b) **COMP-VT y COMP-VC:** PAGO_CONSERVACION_ANIOS desde el cierre fiscal del ejercicio, el mismo cálculo de Axia RH, nunca desde el 31 de diciembre. (c) **Copia preservada sin asunto** (COMP-TI 11.2): COMPLIANCE_TIC_PRESERVACION_MESES desde COMPLIANCE_TR_EJECUCION_FIN; al vencer, tarea de eliminación con su constancia. (d) **COMP-PO-035:** la política y sus acuses, mientras esté vigente y ANIOS_CONSERVACION_DISCIPLINARIOS años más, nunca menos de 5; los exámenes y canalizaciones, 5 años. (e) **NOM037-PT sin Axia NOMs:** CONSERVACION_NOM037. (f) **Registros de fatiga:** se entregan solo por orden de autoridad o para defender un derecho en juicio, con motivo y bitácora. (g) La constancia de negativa se conserva igual que la política (reglas, 4.8 bis). (h) Que una denuncia la registró la persona señalada queda solo en la bitácora del folio, que ve AEXIS. (i) **Mensajes a Recursos Humanos** (PORTAL_MENSAJE_RH): lo mismo que los registros de la NOM-037, durante la modalidad y 24 meses después |
| Axia REPSE (21/12/2026) | **Filas C1 a C11** de `axia-repse/especificaciones/00-base-comun-axia-repse.md`, sección 11 (sustituyen el detalle de los encargos del 19 y 20/12/2026) | Se cargan sin cambio |
| AEXIS: autodiagnósticos para prospectos (19/12/2026) | CONSERVACION_AUTODIAG_PROSPECTO: 12 meses desde el envío del informe, con supresión automática | No son datos de un cliente; los conserva AEXIS como responsable |

---

## 5. Ciclo de conservación de cada documento

### 5.1 Estados (CONS_ESTADO)
| Estado | Color (semáforo) | Qué significa |
|---|---|---|
| Vigente | Verde | Dentro de su plazo |
| Plazo cumplido | Ámbar | Ya puede eliminarse o anonimizarse; espera decisión |
| Retenido | Azul | Hay una retención por litigio u otro motivo; no se elimina |
| Bloqueado | Gris | Fuera de uso ordinario: solo lo ven Administración AEXIS, Consultoría y el Administrador de la Empresa para defensa legal; nadie más lo consulta ni lo descarga |
| Anonimizado | Gris | Se quitaron los datos que identifican a las personas; quedan las cifras. Queda su renglón en el acta |
| Eliminado | Gris | Ya no existe; queda su registro en el acta de eliminación |

### 5.2 Fecha de vencimiento
CONS_FECHA_VENCE se calcula al ocurrir el evento de inicio (por ejemplo, con BAJA_FECHA) y se recalcula si cambia la tabla. Un cambio de la tabla **nunca acorta** el plazo de documentos ya generados sin aprobación de Administración AEXIS; si lo alarga, se aplica a todos.

### 5.3 Al cumplirse el plazo
- **Nada se elimina automáticamente.**
- El primer día de cada mes, el Administrador de la Empresa y Consultoría reciben en su bandeja «Documentos que cumplieron su plazo de conservación», agrupados por tipo, con la acción que propone la tabla.
- Pueden:
  - **aprobar** la acción (eliminar o anonimizar);
  - **retener**, con motivo (5.4);
  - **bloquear**, si conviene conservarlos solo para defensa, con plazo de bloqueo (CONS_BLOQUEO_MESES).
- Si en CONS_DIAS_DECISION (60 por omisión) nadie decide, los documentos pasan a **Bloqueado**: dejan de usarse sin perderse. El pendiente sigue abierto.

### 5.4 Retención por litigio (CONS_RETENCION)
- La registran el Administrador de la Empresa o Consultoría: motivo (juicio, inspección, requerimiento de autoridad, queja, solicitud de derechos de la persona titular, auditoría), alcance (persona, centro, línea, tipo de documento o fechas), fecha y quién la ordenó.
- Mientras esté vigente, nada de su alcance se bloquea ni se elimina, aunque haya cumplido su plazo.
- Se levanta con motivo, y entonces se reanuda el ciclo.
- **Propuesta por una línea** (21/12/2026, encargo de Axia REPSE, F6): al registrar una diligencia (inspección, requerimiento, revisión), la línea propone la retención con su motivo y alcance; queda como pendiente del Administrador de la Empresa o de Consultoría, que la confirman o la rechazan con motivo. Mientras se decide, nada de ese alcance se elimina.
- Una solicitud de cancelación u oposición en trámite (usuarios, 7.1) retiene automáticamente los datos de esa persona hasta que se resuelva.

### 5.5 Eliminación
- Al aprobarse, el sistema elimina los archivos y sus datos del almacenamiento principal. De los respaldos se eliminan al cumplirse su rotación (CONS_RESPALDO_DIAS), y mientras tanto no se restauran.
- Se genera un **acta de eliminación** (DOC_FOLIO tipo ELI) con:
  - lista de documentos (folio, tipo, persona por iniciales o número de empleado, fechas);
  - la huella de cada uno;
  - la regla de la tabla aplicada;
  - quién aprobó y cuándo.

  El acta se conserva CONS_ACTA_ANIOS (10 por omisión) y es la prueba de que se eliminó conforme a una regla y no para ocultar algo.
- **Anonimizar:** se quitan nombre, CURP, RFC, número de empleado y cualquier dato que identifique; se conservan cifras para estadística (por ejemplo, tasas de accidentes o avance de capacitación).
- **Quién anonimiza (09/12/2026, N4.5):** la plataforma anonimiza su registro del documento y, al aprobarse, avisa al módulo dueño de los datos (evento CONS_ANONIMIZAR) para que quite los datos de persona de sus propias tablas (por ejemplo, las respuestas de la DNC o las evaluaciones) y deje los totales. El módulo confirma. Hasta que confirma, el estado es «Plazo cumplido» con la marca «Anonimización en curso». El acta registra ambas confirmaciones.
- El acta se llama **acta de eliminación y anonimización** cuando incluye las dos acciones; conserva el tipo ELI.

### 5.6 Situaciones especiales
| Situación | Qué pasa |
|---|---|
| Baja de la Persona Trabajadora | Pierde el portal (decisión 29). Sus documentos siguen su plazo, contado desde BAJA_FECHA. El derecho de acceso después de la baja se atiende por el medio que fije la Empresa (usuarios, 7.1) |
| Reingreso | Los documentos de la relación anterior siguen su propio plazo (decisión 42) |
| Cancelación del cliente | Exportación completa en LINEA_EXPORTACION_DIAS, con huellas y datos de localización (decisión 34). Vencido el plazo, se devuelven o eliminan según el contrato de servicios de AEXIS, con acta de eliminación general. Desde ese momento, la conservación es responsabilidad de la Empresa con lo exportado |
| Expediente clínico | Lo conserva el servicio médico que lo genera (Axia RH, 5.6). La plataforma solo guarda el dictamen de aptitud y el resultado confirmado |
| Datos individuales de la NOM-035 | Su plazo (NOM035_CONSERVACION_ANOS). Al cumplirse, la acción por omisión es anonimizar, para conservar los resultados agregados, salvo que Axia NOMs fije otra en su fila |
| Archivos de campo en el teléfono | No son conservación: se borran al sincronizar (componentes de campo, 1.2) |

---

## 6. Respaldo y formatos

- Respaldos cifrados en al menos dos ubicaciones distintas, con prueba de restauración periódica (decisión técnica del programador).
- Los documentos se guardan en un formato para largo plazo (por ejemplo, PDF/A). Si alguna vez se migra de formato, se conserva el original con su huella y la copia migrada se liga a él; la prueba sigue siendo el original.
- Los archivos firmados nunca se regeneran ni se convierten: se conservan tal como se firmaron.

---

## 7. Escenarios

| Escenario | Qué pasa |
|---|---|
| Demanda de una persona dada de baja hace once meses | Consultoría registra la retención por litigio sobre esa persona; nada suyo se elimina aunque cumpla plazo; se genera el paquete pericial |
| Inspección de la STPS en un centro | Retención por inspección sobre el centro y las NOMs; expediente para inspección (reglas 1.12) |
| Alguien de la Empresa pide borrar el registro de una consulta | No es posible; se le explica que la bitácora solo se corrige con un registro nuevo |
| La verificación mensual detecta un PDF alterado | Aviso a AEXIS; se recupera la copia íntegra del respaldo; incidente en bitácora; si no hay copia íntegra, se informa a la Empresa con la huella original como prueba de lo que existía |
| Nadie decide sobre documentos con plazo cumplido | A los 60 días pasan a Bloqueado; el pendiente sigue abierto |
| Una línea alarga un plazo por una reforma | Se aplica a todos los documentos, también a los que estaban en «Plazo cumplido» si aún no se eliminaban |

---

## 8. Integración con las líneas

| Línea | Qué toma | Qué decide |
|---|---|---|
| Todas | Bitácora general, huellas, verificación, ciclo de conservación, retención y actas | Plazos, fuentes y acción al cumplirse de sus documentos; qué eventos propios registran además de los mínimos |
| Firma electrónica | Conservación de evidencias igual al documento; sello diario con NOM-151 si se contrata | — (resuelve su pendiente de conservación) |
| Axia RH | Sus 23 filas cargadas; expediente restringido después de la baja (usuarios, 8.5 bis), distinto de «Bloqueado» | Sus plazos |
| Axia CYA | Sus 15 filas cargadas | Sus plazos |
| Contrato de servicios de AEXIS (fuera del proyecto) | Devolución o eliminación al cancelar; respaldos; atención de requerimientos | Ya está en los pendientes del corte de usuarios (sección 4, punto 12) |

---

## 9. Decisiones técnicas del programador

1. Almacenamiento de la bitácora en modo solo agregar y su cadena de huellas.
2. Proveedor del sello de tiempo diario (o constancia NOM-151 si se contrata).
3. Respaldos, ubicaciones, cifrado, rotación (CONS_RESPALDO_DIAS) y pruebas de restauración.
4. Formato de largo plazo y herramienta de verificación de huellas.
5. Rendimiento de la consulta y la exportación de la bitácora con filtros.

---

## 10. Pendientes de validación

1. Reglamento de la LFPDPPP 2025: ajustar, si hace falta, el bloqueo y la supresión (5.3 y 5.5).

---

## 11. Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| BIT_EVENTO | Sistema | Registro de 2.2 | Solo se agrega; cadena de huellas | Bitácora general y vistas particulares |
| BIT_TIPO | Catálogo de la plataforma (las líneas agregan los suyos) | Tipo de evento con grupo y si es consulta de dato sensible | — | Filtros y reglas de visibilidad |
| BIT_SELLO_DIARIO | Sistema, por día | Huella del último registro y constancia o sello de tiempo | Uno por día | Prueba de fecha de la bitácora |
| BIT_SEGURIDAD_MESES | Configuración de la plataforma (AEXIS) | Meses | 12 a 120; 24 por omisión | Conservación de registros de acceso |
| TABLA_CONSERVACION | Tabla global con vigencia (AEXIS; filas de las líneas) | Filas de 4.1 | Plazo y fuente obligatorios por fila | Fechas de vencimiento |
| CONS_ESTADO | Sistema, por documento o dato | Vigente · Plazo cumplido · Retenido · Bloqueado · Anonimizado · Eliminado |
| CONS_ANONIMIZAR | Evento al módulo dueño | Aviso y confirmación de anonimización | La confirmación del módulo es obligatoria para pasar a «Anonimizado» | Anonimización en las tablas de la línea | — | Acceso y bandeja |
| CONS_FECHA_VENCE | Calculada, por documento o dato | Fecha | Desde el evento de inicio; nunca se acorta sin aprobación de AEXIS | Paso a «Plazo cumplido» |
| CONS_RETENCION | Evento | Registro: motivo, alcance, fechas, quién la ordenó, levantamiento | Motivo obligatorio | Suspende bloqueo y eliminación |
| CONS_BLOQUEO_MESES | Por decisión de bloqueo | Meses | 1 a 120 | Fin del bloqueo |
| CONS_DIAS_DECISION | Configuración de la plataforma (AEXIS) | Días | 30 a 180; 60 por omisión | Bloqueo si nadie decide |
| CONS_RESPALDO_DIAS | Configuración de la plataforma (AEXIS) | Días | Lo fija el programador | Eliminación en respaldos |
| CONS_ACTA_ANIOS | Configuración de la plataforma (AEXIS) | Años | 5 a 20; 10 por omisión | Conservación del acta de eliminación |
| CONS_VERIFICACION | Sistema, por archivo | Fecha de la última verificación y resultado | Mensual | Aviso de integridad |
| DOC_FOLIO_TIPO «ELI» | Catálogo de folios | Acta de eliminación | — | Folio del acta |

Los prefijos BIT_ y CONS_ quedan reservados para esta función.
