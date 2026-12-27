# AXIA NOMs — MÓDULO NOM-035: FACTORES DE RIESGO PSICOSOCIAL

**Especificación para programación v1.5** · 27/12/2026 · Cerebro de Axia NOMs

**Estado.** v1.5 emitida el 27/12/2026, con aprobación final del usuario el 27/12/2026 (PR 221). Atiende los encargos de Axia Compliance del 26 y 27/12/2026 y sustituye a la v1.4 (23/12/2026; aprobación final del usuario ese día), que queda en el historial (commit 0825b07).

**Cambios respecto de la v1.4** (27/12/2026):

| Sección | Cambio | Origen |
|---|---|---|
| 3.12 y modelo NOM035-PO | **Texto corregido de la política**: alcance según el número de personas del centro, exámenes con los límites del 5.6, un solo protocolo, quejas, acontecimientos traumáticos severos y constancia de entrega. Detalle en el apartado I del modelo | Propuesta de Axia Compliance del 27/12/2026 |
| 3.12, 10 y 15.2 | **Condición de generación:** COMP-PO-035 (texto completo) en lugar de NOM035-PO solo con Axia Compliance activa **y** CANAL_DENUNCIAS_PLATAFORMA = Sí. Antes decía «CANAL_DENUNCIAS no vacío», que daba la política equivocada con un canal ajeno a la plataforma | Encargo de Axia Compliance del 27/12/2026 |
| 3.12 y 12 | **Advertencia al firmar** NOM035-PO si no consta el acuerdo del protocolo. No bloquea | Consecuencia del texto corregido (5.2) |
| 3.12 y 14 | **Acuse por persona** con tres tipos (lectura, impreso y constancia ante dos testigos), aparte de la difusión por centro, que es la que pide la norma | Encargos de Axia Compliance del 27/12/2026 |
| 3.8, 3.8 bis, 4.3, 11, 12, 13, 14 y 15.3 | **NOM035_VALORACION agrega «No autorizó»**, con constancia sin motivo (NOM035-NA), como evidencia de N035-06. En inspección se informa el número, sin nombres | Encargo de Axia Compliance del 27/12/2026 |
| 14 | **Fundamento de N035-06 y N035-09 en centros de hasta 15 personas:** el art. 43, fracs. IV y VI, del Reglamento Federal de Seguridad y Salud en el Trabajo, porque el numeral 2 de la norma no los incluye. Ninguna fila cambia de alcance | Hallazgo de Cerebro al cotejar el encargo |
| 3.13 (nueva) | **Uso con Axia Compliance y sin Axia NOMs** de siete datos de este módulo; al contratar Axia NOMs se toman sin volver a pedirlos | Encargo de Axia Compliance del 27/12/2026 |
| 14 | COMP-PA acredita también 8.2 h) 1 y 3 (D19 y D20); CMP-TF-03 conserva el acuerdo anterior mientras rija la versión anterior; conteo aparte de las constancias de negativa; efecto de las versiones nuevas del canal y del protocolo en CMP-CP-01 a 03 | Avisos de Axia Compliance del 26 y 27/12/2026 |
| 18 | Casos 68 a 80 | — |

**Estado de la v1.4.** Emitida el 23/12/2026 y **aprobada por el usuario ese día (aprobación final)**. Atiende los encargos de Axia RH y de Axia Compliance del 22 y 23/12/2026 y sustituye a la v1.3 (18/12/2026; aprobación final del usuario el 21/12/2026), que queda en el historial (commit 7d8b518).

**Cambios respecto de la v1.3** (23/12/2026):

| Sección | Cambio | Origen |
|---|---|---|
| 15.1, 15.4 y ficha de la Guía V | **SINDICALIZADO se elimina.** «Tipo de personal» ya no propone «Sindicalizado»: lo contesta la persona. El sistema solo propone «Confianza», cuando CLASIFICACION del puesto lo indica. Las tres opciones se muestran siempre, también con SINDICATO = No | Encargo de Axia RH del 22/12/2026 |
| 10, 14 y 15.2 | **Evidencia de tres políticas de Axia Compliance** para las medidas del capítulo 8: trabajo flexible (COMP-TF), prevención de la fatiga (COMP-PF) y puertas abiertas (COMP-PA). Se muestra en N035-04 y como soporte de acciones del programa; no cambia ningún estado por sí sola | Encargos de Axia Compliance del 22/12/2026 |
| Catálogo de acciones | **D13** pide definir de común acuerdo con el personal los casos de emergencia familiar y los mecanismos de protección, para todos los clientes | Tabla del numeral 10.2 de la NOM; encargo de Axia Compliance del 22/12/2026 |
| 3.12 | La versión propia de Axia Compliance (COMP-PO-035) va en su v1.4 y su variante en la v1.2.1. NOM035-PO no cambia | Aviso de Axia Compliance del 23/12/2026 |
| 3.12 | NOM035-PO se imprime con la **carátula común** de las políticas. Su texto no cambia | Ofrecimiento de Axia Compliance del 22/12/2026 |
| 18 | Casos 59 a 66 | — |

**Estado de la v1.3.** Modelo aprobado por el usuario como definitivo (02/12/2026). La v1.3 atiende los encargos pendientes al 18/12/2026 (revisión «Encargos de Axia NOMs al 18/12/2026», sección D) y sustituye a la v1.2, que queda en el historial. Integra en el texto las notas de Cerebro del 08, 09 y 13/12/2026, que ya no se repiten como notas. La v1.3 la aprobó el usuario el 18/12/2026; **aprobación final el 21/12/2026**.

**Cambios respecto de la v1.2** (18/12/2026):

| Sección | Cambio | Origen |
|---|---|---|
| 0, 1, 3.2, 3.12 y 14 | **Instalaciones de clientes REPSE:** la NOM-035 no aplica en la instalación; el personal que presta servicios ahí entra en el universo, el tramo, la evaluación, la política y la difusión de su centro de adscripción (CT_DOMICILIO). Advertencia de difusión que no llega a ese personal | Mapa, 09/12/2026 (N3.1, decisión del usuario); `revision-corrida-4.md`, sección 3 |
| 2, 10, 15.2, 15.3, 16 y 18 | **AV-1 de la NOM-037** de tipo «acontecimiento traumático severo» abre la Guía I individual igual que una CSH_CANALIZACION de ese tipo; la descripción solo la ve el responsable de la NOM-035. Nuevos valores de NOM035_GUIA1_MOTIVO | Mapa, 08/12/2026 (de la NOM-037 v1.0) |
| 3.7, 10.2, 15.3 y 18 | **NOM035_PROGRAMA_ALCANCE** deja de ser texto libre: «Todo el centro» o lista de áreas que cumplen NOM035_GRUPO_MIN, más descripción opcional | Mapa, 09/12/2026 (A3.7 de la corrida 4) |
| 10.2 | **Dimensiones para la DNC:** su valor es NOM035_DIMENSIONES_PCT, en porcentaje y sin nivel, solo con el total del centro (lo dice expresamente) | Mapa, 09/12/2026 (A3.6 de la corrida 4) |
| 3.11 | Las evidencias cargadas antes en N035-16 no se migran | A3.8 de la corrida 4 |
| 3.6, 12 y 15 | **Correo de NOM035_ENVIOS:** texto aprobado, con NOTIF_REMITENTE_NOMBRE y NOTIF_CORREO_REPORTES; sin nombre, nivel ni resultados; documento solo por enlace, nunca adjunto | Mapa, 13/12/2026 (corrida 5); encargo de Axia Plataforma del 14/12/2026 |
| 7.3, 13.1 y 15 | AEXIS_CORREO_ALERTAS no existe (Axia Plataforma, 14/12/2026): los avisos a AEXIS van por perfil (NOTIF_TIPO). NOM035_REMITENTE lee NOTIF_REMITENTE_NOMBRE | Encargo de Axia Plataforma del 14/12/2026 (depuración) |
| 14, 8.2, 16, 17 y 18 | **N035-14:** con canal de la plataforma (Axia Compliance o variante para clientes que solo tienen Axia NOMs) lee CANAL_DENUNCIAS y el estado de CMP-CP-03; manual solo para un mecanismo propio. Se cierra el pendiente del nombre canónico (CANAL_DENUNCIAS) | Mapa, 13/12/2026 (corrida 5); avisos de Axia Compliance del 13/12/2026 |
| 14 y 10 | **Evidencia desde Axia Compliance:** N035-08 toma CMP-CP-02 y CMP-CP-03; N035-14, CMP-CP-03; N035-04, CMP-CP-01. N035-01 sigue con la política (NOM035-PO o COMP-PO-035), porque el protocolo no es la política del 5.1 | Encargo de Axia Compliance del 15/12/2026 |
| 3.7, 4.4, 10, 14, 15.3 y 17 | **Acciones de la ruta de entorno** del canal en el programa del centro (pendiente 13.3 de Axia Compliance). Decisión del usuario del 18/12/2026 (P-1): acción del programa validada por AEXIS | Encargo de Axia Compliance del 15/12/2026; decisión del usuario |
| 3.12 | COMP-PO-035 sustituye 6.1, 6.2 y 9.2.3 de NOM035-PO solo con Axia Compliance activa; con la variante para clientes que solo tienen Axia NOMs, la política sigue siendo NOM035-PO | Avisos de Axia Compliance del 13/12/2026 (informativos) |
| 18 | Casos 45 a 58 | — |

**Alcance de la v1.2** (06 y 08/12/2026). La v1.2 atendió los dos encargos del mapa del 06/12/2026: la interfaz con Axia CYA (`especificaciones/interfaz-con-axia-cya.md`, sección 4) y la corrida 2 de experiencia (`especificaciones/corrida-2-experiencia-de-axia-noms.md`, secciones 3 y 4). La actualización del 08/12/2026 agrega la política de prevención (NOM035-PO), la actividad del centro, el texto aprobado del aviso de la DNC y la carga inicial de CAP_RELACIONADA confirmada por AEXIS. Incluye además los encargos del mapa del 02/12/2026 para la NOM-035:
- C15: hoja membretada solo en lo que AEXIS emite como trabajo propio;
- C16: periodicidades por mes calendario, con aviso el día exacto;
- plazo propio de ajuste por cambio de tramo (NOM035_DIAS_AJUSTE_TRAMO) y entrada al plan anual de cumplimiento;
- recepción de canalizaciones de la comisión de seguridad e higiene (P10);
- acción D02 limitada a condiciones del ambiente de trabajo;
- conteo por lugar de prestación (diccionario v1.3 y v1.4);
- C22: variables que la NOM-035 entrega al diagnóstico de la NOM-030, con los nombres que esa especificación ya usa (sección 10.1).

**Fuente normativa.**
- NOM-035-STPS-2018, edición impresa del DOF del 23/10/2018: num. 4.6, 4.7, 4.9, 4.12, 5.1 a 5.8, 6.1 a 6.7, 7.1 a 7.9, 8.1 a 8.5, Guías de referencia I a V (GR.I, II.1, II.2, III.1, III.2, Tablas 2 a 7, Ecuación 1; la IV, como referencia de la política).
- LFPDPPP (última reforma DOF 14-11-2025): arts. 2, 7, 8, 9 y 15; derecho de acceso; deber de seguridad.
- LFT: arts. 58, 132 fr. XXXI, 330-E fr. VI y 519.
- NOM-019-STPS-2011: 4.13, 9.5 y 9.12 (solo para la acción D02).
- NOM-035, 8.2 i) 1) a 3) y 10.4 (conservación de evidencias de al menos un año), verificados el 06/12/2026 en la conversación «DNC» de Axia CYA (registro de Axia CYA).

**Documentos de diseño.** Sirven para entender el porqué; en el detalle, **manda esta especificación**.

| Documento | Enlace |
|---|---|
| Aviso de privacidad para la evaluación de factores de riesgo psicosocial (NOM-035) | https://claude.ai/artifact/Xmhmi2wAPudwpEe1XjHHnT |
| NOM-035 – Catálogo de ítems (Guías I, II y III), hoja «Ítems» y «Cortes» | https://claude.ai/artifact/3qhbH3FL3hXYhLgN1Guhmy |
| NOM-035 – Carga de plantilla, constancia y actualización de datos | https://claude.ai/artifact/NTmXjAqbbXBsFPV63Xjst8 |
| NOM-035 – Ficha de la Guía V y reglas de calificación | https://claude.ai/artifact/BBjXRhevPPejjQb8fkdEAV |
| NOM-035 – Flujo de la evaluación y textos del sistema | https://claude.ai/artifact/RXSy7FnXWdidEyY6vXcmFV |
| NOM-035 – Ficha individual, reporte del centro y versión para el personal | https://claude.ai/artifact/MtLqmFXPEdhNiEcXuNGfaW |
| NOM-035 – Informe de resultados y programa de intervención | https://claude.ai/artifact/2vfg6ikuU7paWjaB7XPNdS |
| NOM-035 – Catálogo de acciones por dominio (hoja, 43 acciones) | https://claude.ai/artifact/6edYLhhpeQPFEKeGJ45j6K |
| NOM-035 – Matriz de permisos por perfil | https://claude.ai/artifact/UissbtheGspcUowoxLCSZe |
| NOM-035 – Alerta de nueva evaluación (7.9) y registros (5.8) | https://claude.ai/artifact/4UqDK6amKLkJnTBuNX3pQE |
| NOM-035 – Modelo de política de prevención de riesgos psicosociales (NOM035-PO) | Documento del proyecto |
| Corte - Módulo NOM-035 (act. 23) | Documento del proyecto |
| Interfaz con Axia CYA (Cerebro, v1.4) | `axia-noms/especificaciones/interfaz-con-axia-cya.md` |
| Corrida 2 de experiencia (Cerebro) | `axia-noms/especificaciones/corrida-2-experiencia-de-axia-noms.md` |
| Revisiones de las corridas 4 y 5 (Cerebro) | `axia-noms/revision-corrida-4.md` (A3.6 a A3.8 y sección 3) y `axia-noms/revision-corrida-5.md` (sección 2) |
| Modelos de avisos de la NOM-037 (AV-1) | `anexos/nom-037/NOM-037 - Modelos de información de riesgos, avisos, mantenimiento y expediente.md`, 2.2 |
| Canal de denuncias y protocolo (Axia Compliance), variante para clientes que solo tienen Axia NOMs | `axia-compliance/especificaciones/Canal de denuncias y protocolo - Especificación para programación.md` (1.1, 2.2, 6 y 9.2); `axia-compliance/modelos/Variante para clientes que solo tienen Axia NOMs.md` |

En el repositorio, los documentos de diseño están en `anexos/nom-035/`, incluido el modelo NOM035-PO.

Fuentes adicionales de la v1.3 (cotejo del 18/12/2026, solo lectura del repositorio en d4065c4): diccionario único v1.24 (LUGAR_TIPO, CT_DOMICILIO, CENTRO_PLANTILLA_NUM, NOTIF_REMITENTE_NOMBRE, NOTIF_CORREO_REPORTES); notificaciones de Axia Plataforma v1.3, 5.1; especificación del canal y protocolo de Axia Compliance, 1.1, 2.2 (ruta de entorno), 6 (CMP-CP-01 a 08) y 9.2. No se volvió a cotejar el texto de la NOM-035 en el DOF: la v1.3 no cita numerales nuevos; usa los ya cotejados (5.1, 5.5, 5.7, 6.5, 8.1 b, 8.2 g).

**Cambios de la v1.2 respecto de la v1.1** (06 y 08/12/2026):

| Sección | Cambio |
|---|---|
| 3.1 | La configuración deja «Configuración NOMs» y pasa al paso 1 de la ruta de la NOM-035: asistente «Configura la evaluación» de cuatro preguntas, que llena AEXIS; parámetros en «Opciones avanzadas», solo para AEXIS (corrida 2) |
| 3.1, 7.3 y 11 | Hasta tres contactos de canalización, del personal o externos; los externos reciben usuario temporal de Axia Plataforma y, antes de ver datos, aceptan un compromiso de confidencialidad (NOM035_CONFIDENCIALIDAD_ACEPTACION) |
| 3.11 (nueva) | Detección de necesidades de capacitación en la fila N035-16: DNC de Axia CYA o carga de una DNC hecha por otro medio (NOM035_DNC_EXTERNA); aviso con acuse para el cliente sin Axia CYA, con el texto aprobado el 07/12/2026 |
| 3.12 (nueva), 3.5 y 6.1 | Política de prevención (NOM035-PO): la genera Axia NOMs en el paso 2 de la ruta para todo cliente, tenga o no Axia Compliance; firma, difusión por centro, revisión; enlace en «Antes de comenzar» |
| 5.6 | NOM035_VISTA_EMPRESA se decide por evento, al emitir el reporte |
| 7.3 | Avisos de vencimiento de la DNC cuando no los da Axia CYA |
| 8.2 | Referencias de N035-01, N035-08, N035-14 y N035-16 |
| 9 y 12 | Actividad del centro para el inciso a) del informe: CENTRO_ACTIVIDAD (encargo a Axia RH); si está vacía, PATRON_ACTIVIDAD |
| 10 y 10.2 (nueva) | Entrega a Axia CYA de resultados por área (NOM035_RESULTADOS_DNC), con la carga inicial de CAP_RELACIONADA confirmada por AEXIS (08/12/2026), y fila de la NOM-035 en MATRIZ_CAPACITACION_NOM; Axia Compliance adopta NOM035-PO |
| 11 | Perfiles asignados en Axia Plataforma; se elimina NOM035_PERFILES |
| 12 y 13 | Nuevo documento NOM035-PO; conservación de la evidencia de la DNC; EXP-035, puntos 1 y 7 |
| 14 | Evidencia de N035-01, N035-08 y N035-16 |
| 15, 16 y 17 | Variables (NOM035_POLITICA_* y las de la DNC), dependencias y pendientes; se cierran la actividad del centro, la verificación de la LFPDPPP (ningún texto cita esos artículos), el texto del aviso de la DNC y la carga de CAP_RELACIONADA |
| 18 | Casos 29 a 44 |

**Cambios de la v1.1 respecto de la v1.0** (02/12/2026):

| Sección | Cambio |
|---|---|
| 7.1 | Valores por omisión aprobados: NOM035_DIAS_CANALIZACION 3, NOM035_DIAS_AJUSTE_TRAMO 30 y NOM035_ACCESO_DIAS 7, en días naturales |
| 7.3 | El plazo de cambio de tramo corre desde la fecha del cambio, se cumple con el cierre de la ventana y se cancela solo si el centro vuelve a su tramo anterior |
| 10 y 10.1 | Nuevas variables derivadas para la NOM-030 (C22): NOM035_EVALUACION_VIGENTE, NOM035_FECHA_EVALUACION, NOM035_NIVEL y NOM035_PROPORCION |
| 15.3 | Grupo «Entregadas a la NOM-030» |
| 17 | Se quitan los valores por omisión de los pendientes |
| 18 | Casos 26 a 28 |

---

> **Nota de Cerebro (21/12/2026; sustituye a la del 19/12/2026).** NOM035_TRAMO **lee PLANTILLA_CENTRO_ADSCRIPCION** (diccionario v1.27, 6) y ya no se calcula en el módulo. Axia Plataforma confirmó que su definición es la de esta especificación: CENTRO_PLANTILLA_NUM del centro, con las suspendidas incluidas, más las personas adscritas al centro (CT_DOMICILIO) que prestan servicios en una instalación de cliente (C38 del mapa, resuelta). La lista de personas del universo (quién se evalúa) sigue la regla de la sección 0; el conteo común solo da el número. Nada más cambia.

> **Nota de Cerebro (23/12/2026; diagrama y documentos de referencia; aprobado por el usuario ese día).** NOM035-PO lleva al final el Anexo 1, documentos de referencia; el programa NOM035-PR, un anexo de documentos de referencia después de la adopción, con renglones que dependen de las acciones D01, D11, D14 y D29. Ninguno lleva diagrama. El informe 7.7, la ficha, el reporte, la versión para el personal, las constancias y los avisos no llevan anexos. Textos: `anexos/nom-035/`, política (B) e informe y programa (2). El diagrama es parte del documento: entra en su huella, lleva texto alternativo y sus marcas [SI …] se resuelven al generar. Un cambio solo en la lista de referencias genera versión nueva con apartados «Anexo de referencias», sin acuse nuevo. Si una marca del cliente cambia un numeral que el diagrama cita, se avisa a AEXIS antes de publicar. Un documento ya firmado no se vuelve a emitir por esto. Sin variables nuevas. Regla común: `axia-compliance/modelos/Carátula de las políticas.md`, sección 4 (decisión DR-1 del usuario, 23/12/2026).

> **Nota de Cerebro (25/12/2026; aviso de Axia Compliance del 23/12/2026).** Axia Compliance ya expone el estado y la fecha de las filas CMP-TF, CMP-PF y CMP-PA de la sección 14. La sección 14 precisa qué fecha es la de cada fila y qué se muestra cuando CMP-PF-07 llega como «Sin datos» (caso 67). COMP-PO-035 (v1.5) usa la misma lista de referencias que NOM035-PO: un cambio en ella se avisa a Axia Compliance por conducto de Cerebro. No cambian obligaciones, estados ni modelos. La especificación sigue en v1.4.

## 0. Convenciones

- **Variables.** Nombres canónicos del diccionario único (v1.4). Los textos usan `{{VARIABLE}}` y `[SI …] … [FIN SI]`; las marcas nunca se imprimen.
- **Cifras.** Ningún plazo, periodicidad ni umbral se escribe en el código ni en los textos. Viven en la configuración NOMs o en tablas de plataforma con vigencia (sección 7). Los textos imprimen fechas ya calculadas.
- **PDF.** Rige la regla general de PROGRAMACION.md: impresión del navegador, sin encabezado ni pie del navegador, con vista previa y «Descargar todos».
- **Texto justificado (23/12/2026, decisión del usuario).** El cuerpo de todos los documentos se imprime justificado: párrafos, numerales, incisos, viñetas y notas, con el último renglón de cada párrafo a la izquierda. Los títulos y subtítulos conservan su formato. Tampoco se justifican las celdas de las tablas, los datos de identificación, los bloques de firma ni los diagramas. La vista previa se ve igual.
- **Marca (C15).**
  - Llevan la hoja membretada de AEXIS (AEXIS_MEMBRETE), como imagen de fondo en cada página: ficha individual, reporte del centro e informe 7.7.
  - Van sin marca y a nombre de la Empresa: política de prevención, programa, versión para el personal, constancias, textos T1 a T12 y expediente de inspección.
  - La marca Axia no aparece nunca. Los correos salen del dominio neutro de la plataforma (NOTIF_DOMINIO), con remitente visible NOTIF_REMITENTE_NOMBRE (notificaciones de Axia Plataforma, 5.1).
- **Unidad de cumplimiento:** el centro de trabajo propio de la Empresa (LUGAR_TIPO = «Centro propio»). Una instalación de cliente (LUGAR_TIPO = «Instalación de cliente») **nunca** es unidad de cumplimiento de la NOM-035: no tiene tramo, evento, filas de la matriz, política, difusión ni periodicidad, y no aparece en la tarjeta ni en la ruta de la NOM-035 (decisión del usuario del 09/12/2026, N3.1: las instalaciones de los clientes no son de la Empresa).
- **Universo de un centro:** las personas con relación vigente a la fecha de corte, incluidas las suspendidas (PERSONA_CENTRO_HISTORIAL), que cumplen una de estas condiciones:
  1. su **lugar de prestación titular** es ese centro (mismo criterio que CENTRO_PLANTILLA_NUM), o
  2. su lugar de prestación titular es una **instalación de cliente** y su **centro de adscripción** (CT_DOMICILIO) es ese centro. Es la excepción de Axia NOMs a la regla de conteo por lugar de prestación, la misma de la NOM-019 y la NOM-030 (`revision-corrida-4.md`, sección 3).

  Fuera de ese caso, CT_DOMICILIO no define el universo. Como CENTRO_PLANTILLA_NUM cuenta a ese personal en la instalación, la NOM-035 no lo usa tal cual: cuenta su propio universo con la regla anterior (1).
- **Configuración propia de la línea:** se guarda en la configuración NOMs, por empresa (base común, 17/11/2026). Desde la v1.2 no se captura en la pantalla «Configuración NOMs», sino en el paso 1 de la ruta de la NOM-035 (3.1). La pantalla general de la Empresa es «Responsables» (corrida 2, sección 3).
- **Pantallas:** rigen las reglas de experiencia de las corridas 1 y 2 (un paso por pantalla, «Guardar y continuar», jerarquía de botones, configuración como preguntas). Nunca se muestra en pantalla un nombre de variable ni una clave de fila.
- **Personas trabajadoras:** todos los textos dirigidos a ellas van de «usted».

---

## 1. Arquitectura

| Entidad | Nivel | Contenido |
|---|---|---|
| Evento de evaluación | Centro + fecha de corte | Tramo, guías, modalidad, ventana, origen de datos, constancia de plantilla, sorteo, estados, cierre |
| Participación | Persona en un evento | NOM035_ESTADO, acceso, aviso aceptado o negativa, selección en la muestra, respuestas, folio, asistida, justificación |
| Respuestas | Participación | Una por ítem del catálogo, con su puntaje; se bloquean al enviar |
| Resultados individuales | Participación | NOM035_GUIA1_RESULTADO, NOM035_CDOM, NOM035_CCAT, NOM035_CFINAL, puntos por dimensión |
| Resultados del centro | Evento | Distribución y promedio por nivel; niveles 0 a 9 del reporte (sección 5.6) |
| Aplicación individual de Guía I | Persona | Motivo, acceso, resultado; fuera de la ventana |
| Canalización | Persona con Guía I positiva | NOM035_CANALIZADO, recordatorios |
| Valoración | Persona | NOM035_VALORACION (dato sensible): origen, fecha, quién, resultado (3.8 bis) y, si no la autorizó, la constancia (v1.5) |
| Política de prevención | Empresa (difusión por centro) | Versiones firmadas, difusión con evidencia, revisiones (3.12) |
| Documentos | Evento o persona | Catálogo de la sección 13, con NOM035_DOC_VERSION y NOM035_MEMBRETE_VERSION |
| Programa | Evento | Alcance, acciones (tareas con estado), adopción, evaluación posterior |
| Periodicidad | Centro | Ancla, vencimiento, estado (sección 7.3) |
| Matriz | Centro propio | Filas N035-01 a N035-16 (sección 14), con estado y evidencia, como en la NOM-030. Nunca en una instalación de cliente |

Cálculos de sistema por centro:
- **NOM035_TRAMO** = «≤15», «16-50» o «>50», con el número de personas del universo del centro (sección 0) a la fecha de corte del evento. Es CENTRO_PLANTILLA_NUM más las personas que prestan servicios en instalaciones de clientes y están adscritas al centro. Para avisos de cambio de tramo se recalcula con cada evento de alta, baja, cambio de centro o cambio de lugar de prestación (PERSONA_CENTRO_HISTORIAL). Mientras Axia Plataforma no tenga un conteo común con esta regla (dependencia, sección 16), el módulo lo calcula.
- **NOM035_GUIAS** = «≤15»: Guía I; «16-50»: Guías I, II y V; «>50»: Guías I, III y V.

Clientes sin Axia RH (modalidad 2): personas y centros vienen de la carga de plantilla (sección 3.2), en las mismas tablas y con los mismos nombres de la capa de datos de Axia RH, sin habilitar funciones de Axia RH (C8).

---

## 2. Procesos

| Proceso | Lo abre | Disparador | Documentos y textos | Firma o acuse |
|---|---|---|---|---|
| Política de prevención | AEXIS o RH | Paso 2 de la ruta; revisión al cerrar cada evaluación o con una reforma | NOM035-PO | Firma del representante legal; difusión por centro con evidencia |
| Carga de plantilla (modalidad 2) | AEXIS | Alta del cliente o nuevo evento | Constancia de plantilla | Firma de quien confirma por la Empresa (PLANTILLA_CONFIRMA_*) |
| Actualización previa de datos | AEXIS (NOM035_ACTUALIZACION_ACTIVA = Sí) | Antes de la ventana | T12; aviso breve si aplica | Aceptación del aviso breve (ACTUALIZACION_AVISO_FECHA_HORA) |
| Evento de evaluación | Solo AEXIS | Periodicidad, centro nuevo, cambio de tramo o decisión de AEXIS | T1 a T8, constancia de cierre | — |
| Sorteo de la muestra | AEXIS | Evento con NOM035_MODALIDAD = Muestra | Constancia del sorteo | — |
| Guía I individual | AEXIS o RH | Escrito del 6.5, hecho en el centro, canalización recibida de la comisión o aviso AV-1 de la NOM-037 | T11 | — |
| Canalización | Sistema | Guía I positiva (GR.I b) | T9, T10 | Registro del contacto de canalización |
| Recepción de canalización (6.5) | Sistema | CSH_CANALIZACION de la NOM-019 de tipo «acontecimiento traumático severo» | Tarea al responsable | — |
| Recepción de aviso de teletrabajo (6.5) | Sistema | NOM037_AVISO de tipo AV-1 con NOM037_AVISO_TIPO = «Acontecimiento traumático severo» | Tarea al responsable (10, NOM-037) | — |
| Calificación y reporte | Sistema al cierre; emite AEXIS | Cierre del evento | Reporte del centro (dos versiones), fichas a demanda | — |
| Informe 7.7 | AEXIS | Reporte emitido (centros de 16 o más) | Informe | Firma del responsable de la evaluación |
| Programa 8.4 | AEXIS (borrador con IA) | Calificación final media o superior, o dominio en alerta | Programa o «Acciones recomendadas» | Validación (AEXIS o profesional de la salud); adopción y firma de la Dirección |
| Difusión | RH | Reporte validado y programa adoptado (o sin programa) | Versión para el personal | Registro de difusión con evidencia |
| Seguimiento del programa | Responsables de acción | Adopción | — | Evidencia por acción |
| Evaluación posterior (8.4 e) | AEXIS | NOM035_EVALUACION_POSTERIOR_FECHA | Nuevo evento | — |

---

## 3. Pantallas

### 3.1 Paso 1 de la ruta: asistente «Configura la evaluación»

Lo llena AEXIS. Si entra una persona de la Empresa, ve el paso con la etiqueta «Lo hace AEXIS» y su estado, sin poder editar. Una pregunta por pantalla, con «Guardar y continuar»:

| # | Pregunta en pantalla | Opciones y precarga | Variable |
|---|---|---|---|
| 1 | **¿Quién es responsable de la evaluación?** «Firma el informe y responde por el método.» | Lista de «Responsables» (RESPONSABLES_NOMS), con AEXIS primero si el contrato lo incluye. Si tiene cédula, se muestra sola (NOM035_RESPONSABLE_CEDULA) | NOM035_RESPONSABLE |
| 2 | **Si alguien necesita atención después de un hecho grave, ¿a dónde lo enviamos?** «Ocurre cuando la Guía I indica que la persona debe valorarse; es confidencial.» | Unidad de medicina familiar del IMSS (o institución de seguridad social) / Servicio médico de la Empresa / Profesional o institución externa (nombre obligatorio). Se precarga con NOM030_DESTINO_CANALIZACION si ya existe | NOM035_CANALIZACION_DESTINO |
| 3 | **¿Quién recibe el aviso confidencial y da seguimiento?** «Solo esta persona y AEXIS verán que alguien necesita atención. No debe ser su jefe directo.» | Una persona del personal o externa (nombre y correo obligatorios); «Agregar otra» hasta tres. A la persona externa, Axia Plataforma le da un usuario temporal con el perfil «Contacto de canalización»; queda activa cuando acepta el compromiso de confidencialidad (sección 11) | NOM035_CONTACTO_CANALIZACION (lista de una a tres personas) |
| 4 | **¿Quién atiende al personal y quién firma el programa?** | Tres campos precargados, cada uno editable: dudas durante la aplicación (Recursos Humanos), consulta de resultados (Recursos Humanos), firma del programa (representante legal) | NOM035_CONTACTO_DUDAS, NOM035_CONTACTO_CONSULTA, NOM035_FIRMANTE_PROGRAMA |

Al terminar: «Listo: la evaluación está configurada. Siguiente: ten tu política de prevención» (paso 2 de la ruta, 3.12).

**Opciones avanzadas** (solo AEXIS, cerradas por omisión; cada una con una línea que dice para qué sirve): NOM035_GRUPO_MIN, NOM035_PERIODO_MESES, NOM035_ALERTA_MESES, NOM035_DIAS_CANALIZACION, NOM035_DIAS_AJUSTE_TRAMO y NOM035_ACCESO_DIAS. Valores y validaciones en la sección 7.1.

Reglas:
- El validador de salud del programa no se elige aquí: se elige al validar cada programa (NOM035_PROGRAMA_VALIDADOR, 3.7).
- Los perfiles no se asignan en la NOM-035 (sección 11).
- Cambiar estas respuestas no altera eventos ya abiertos, salvo los contactos: un cambio de NOM035_CONTACTO_CANALIZACION rige para los avisos que se generen desde ese momento, y las canalizaciones abiertas pasan al nuevo contacto con registro en NOM035_BITACORA_ACCESOS.

### 3.2 Carga de plantilla y constancia (modalidad 2)

Reglas completas en «Carga de plantilla, constancia y actualización de datos»:
- **Fuentes:** nómina en Excel (mapeo de columnas guardado por cliente en CARGA_MAPEO_NOMINA), cédula de determinación del SUA en PDF o formato propio.
- **Cédula del SUA:**
  - se leen solo encabezado, NSS, nombre, RFC/CURP, clave de ubicación y movimientos;
  - se descartan SDI, días, incapacidades, ausentismos y cuotas;
  - el control se hace contra «Total de Cotizantes» (NOM035_CARGA_CONTROL);
  - se excluyen las bajas.
- **Asignación de centro:** por separado, o por clave de ubicación (CARGA_CLAVE_UBICACION). La clave no se guarda por persona. El centro asignado es el lugar de prestación. Si la persona presta servicios en una instalación de un cliente, AEXIS registra, en la misma capa de datos de Axia RH (C8), su centro de adscripción (CT_DOMICILIO) y su lugar de prestación en la instalación del catálogo CLIENTE_INSTALACION_* (PERSONA_CENTRO_HISTORIAL). No se crea ningún dato nuevo, y la instalación no se vuelve centro de la NOM-035 (sección 0).
- **Actividad del centro:** si el centro tiene una actividad distinta de la empresa, AEXIS la captura en CENTRO_ACTIVIDAD.
- **Constancia de plantilla:** obligatoria antes de abrir accesos.

### 3.3 Alta del evento (solo AEXIS)

Campos, requisitos para abrir y advertencias: «Flujo de la evaluación», apartado 1, y sección 6.1 de esta especificación. AEXIS fija la ventana y el calendario de recordatorios. Al abrir se congelan tramo, fecha de corte, guías y modalidad.

### 3.4 Tablero de avance

- **AEXIS, en tiempo real desde su usuario:** conteo por estado, pendientes, canalizaciones vencidas, acciones vencidas y estado de periodicidad de cada centro de todos sus clientes (usuario maestro, encargo a Axia Plataforma).
- **RH:** estado de cada persona, marcado de justificadas, prórrogas solicitadas.
- **Dirección:** solo conteos.
- **Jefaturas:** sin acceso al avance.

### 3.5 Recorrido de la Persona Trabajadora

1. Identificación con segundo dato:
   - con enlace personal, código de un solo uso enviado al mismo correo o celular;
   - con hoja impresa, NOM035_CODIGO_ACCESO más la fecha de nacimiento, que se toma de TRAB_CURP y no se guarda aparte.
2. Aviso de privacidad con casilla. Si no lo acepta, se genera la constancia de negativa, sale la alerta y termina el recorrido. Puede volver y aceptar mientras la ventana esté abierta.
3. «Antes de comenzar». Si hay una política de prevención firmada, la pantalla agrega el enlace para leerla (3.12).
4. Guía I (regla GR.I).
5. Guía II o III, con sus filtros, solo si la persona la tiene asignada.
6. Ficha de la Guía V, precargada.
7. Revisión. No se puede enviar con preguntas sin contestar.
8. Pantalla final y acuse con folio (T6), igual para todas las personas.

Comportamiento:
- Las respuestas se guardan al momento. La persona puede pausar mientras su acceso esté vigente.
- Al enviar, las respuestas se bloquean y la persona ya no las ve.
- Lo que no se envía no se califica.
- Modo de equipo compartido: la sesión se cierra al enviar o tras inactividad, y el equipo no guarda respuestas.
- Aplicación asistida (NOM035_ASISTIDA): solo la asiste el responsable de la evaluación, nunca un superior jerárquico.
- Compatible con lectores de pantalla.

### 3.6 Resultados (AEXIS)

- Ficha individual en pantalla: búsqueda por nombre, filtros por nivel, dominio y grupo, paso de una persona a la siguiente. Contenido en la sección 5.5.
- Reporte del centro interactivo: de cada barra se baja al nivel siguiente.
- Bitácora de envíos (NOM035_ENVIOS) con nombre y correo abiertos por destinatario, y envíos externos con evidencia opcional.
- **Correo de NOM035_ENVIOS** (texto aprobado en la revisión de la corrida 5, sección 2, con los ajustes de Axia Plataforma del 14/12/2026; se programa literal):

  > **Asunto:** Documento confidencial de {{NOTIF_REMITENTE_NOMBRE}}
  >
  > Le enviamos un documento confidencial relacionado con la evaluación de factores de riesgo psicosocial de {{NOTIF_REMITENTE_NOMBRE}} (NOM-035-STPS-2018).
  >
  > Ábralo con este enlace: {{ENLACE}}
  >
  > El documento es para su uso exclusivo: no lo reenvíe ni lo comparta. Si lo recibió por error, no lo abra y avise a {{NOTIF_CORREO_REPORTES}}.
  >
  > Este es un mensaje automático; no lo responda.

  Reglas:
  - el asunto y el cuerpo nunca llevan el nombre de la persona evaluada, su nivel ni ningún resultado;
  - el documento **no va adjunto**: se abre con el enlace, porque la bitácora registra la apertura;
  - {{ENLACE}} es el enlace del envío que ya genera la plataforma (no es variable de la línea);
  - sale del dominio neutro, sin las marcas Axia ni AEXIS;
  - el mismo texto sirve para una ficha individual, el reporte y el informe.

### 3.7 Programa y seguimiento

- Borrador de la IA con las validaciones de la sección 6.4. AEXIS lo edita y lo valida. Al validar se registra quién valida (NOM035_PROGRAMA_VALIDADOR: AEXIS o un profesional de la salud).
- **Alcance (NOM035_PROGRAMA_ALCANCE)**, pantalla con una pregunta: «¿A quién aplica el programa?»:
  - «Todo el centro» (opción por omisión), o
  - «Solo algunas áreas»: lista de casillas con las áreas del centro. Solo se pueden marcar las que tienen al menos NOM035_GRUPO_MIN respuestas en el evento; las demás aparecen deshabilitadas con la leyenda «Se atiende dentro de “Todo el centro”», sin decir cuántas respuestas tiene. Si queda una sola área por debajo del mínimo junto a otras elegibles, aplica la regla contra la resta (5.7).
  - Descripción opcional (texto), que pasa por la validación 6.4, punto 4.
  
  Las personas de CAP-035-01 (10.2) son las de las áreas elegidas, o de todo el centro, a la fecha de la asignación.
- La Empresa (RH y Dirección) puede proponer cambios antes de adoptar; cada cambio vuelve a validar el contenido mínimo.
- Adopción y firma de la Dirección (NOM035_FIRMANTE_PROGRAMA).
- Cada acción es una tarea con estado, responsable, fechas y evidencia.

**Acciones que vienen del canal de denuncias (ruta de entorno de Axia Compliance).** *Decisión del usuario del 18/12/2026 (P-1).* Cuando la Unidad de Atención entrega a la persona de enlace una propuesta de acciones de un folio de la ruta de entorno (canal y protocolo de Axia Compliance, 2.2), la Empresa puede cargarla en la NOM-035 del centro:
1. **Botón** «Agregar una acción de prevención» en el programa del centro. Lo usan RH o la persona de enlace del canal.
2. **Qué se captura:** una acción del catálogo (NOM035_CATALOGO_ACCIONES; no se admiten acciones fuera del catálogo, 6.4, punto 5), su descripción, responsable, fechas y alcance con la misma regla de NOM035_PROGRAMA_ALCANCE (todo el centro o áreas con el mínimo).
3. **Sin datos del folio:** ni número, ni fecha de la queja, ni hechos, ni personas. El origen se guarda como «Canal de denuncias» (NOM035_ACCION_ORIGEN). Lo ven solo AEXIS, RH y la Dirección; no se imprime en el programa, en la versión para el personal ni en EXP-035.
4. **Validación de AEXIS** antes de que cuente: revisa las reglas 6.4, puntos 3 a 5 (sobre todo que la descripción y el alcance no permitan identificar a quien se quejó). AEXIS puede regresarla con observaciones.
5. **Dónde cuenta:**
   - con programa adoptado: es una acción más del programa vigente, con estado y evidencia (4.4), y entra al texto del programa en su siguiente versión. No pide nueva firma de la Dirección mientras no cambie el contenido mínimo;
   - sin programa (centro de 15 o menos, o sin programa exigido): se registra como medida del capítulo 8 y es evidencia de N035-04.

### 3.8 Registros del 5.8 (por centro)

Vista con el historial de todos los eventos:
- a) informes;
- b) programas con su avance y evidencias;
- c) personas con exposición comprobada (NOM035_VALORACION). Solo lo ven AEXIS y el contacto de canalización. Las filas «No autorizó» no entran aquí: el 5.8 c) pide los nombres de quienes recibieron el examen y en quienes se comprobó la exposición.

### 3.8 bis Exámenes y evaluaciones: resultado y constancia (v1.5; 5.5 y 5.6)

- **Cuándo se registra una fila:** al canalizar a una persona con Guía I positiva (5.5) o al ofrecerle un examen o evaluación por violencia laboral o por factores de riesgo psicosocial (5.6: signos o síntomas y, además, el resultado de la identificación o una queja).
- **Resultado:** Pendiente · Realizada con exposición comprobada · Realizada sin exposición comprobada · No acudió · **No autorizó**. «No acudió» es de quien aceptó y no se presentó; «No autorizó», de quien decidió no hacerse el examen.
- **Al marcar «No autorizó»** el sistema genera la constancia NOM035-NA. No pide motivo ni ofrece un campo para escribirlo; tampoco lleva diagnóstico, señales, origen ni firma de la persona:

  > El {{fecha}} se ofreció a {{TRAB_NOMBRE}} un examen o evaluación a cargo de la Empresa. La persona decidió no autorizarlo. Puede hacerlo después. Esta constancia no tiene efectos disciplinarios.

- **Puede cambiar de opinión.** Si después lo autoriza, se agrega el nuevo resultado y se conserva la constancia. No hay recordatorios a la persona.
- **Quién la ve:** el contacto de canalización y AEXIS, nadie más. RH, la Dirección, la jefatura y la comisión no ven ni el conteo por área. Cada acceso queda en NOM035_BITACORA_ACCESOS.
- **En inspección** se informa el número, sin nombres, solo si la autoridad pregunta por el 5.6 (13.2).
- **Alcance de esta evidencia.** La norma no dice qué pasa si la persona se niega. La constancia prueba que la Empresa ofreció el examen y lo puso a su cargo; que baste para el 5.6 es interpretación nuestra. Obligar a la persona no es alternativa: es un dato sensible y requiere su autorización.

### 3.9 Expediente de inspección (EXP-035)

PDF sin datos individuales. Lo generan AEXIS o RH. Contenido en la sección 13.2.

### 3.10 Usuario maestro de AEXIS (Axia Plataforma)

- Carga de AEXIS_MEMBRETE:
  - PDF de una página carta, que se convierte en imagen;
  - márgenes del área de texto;
  - vista previa en dos páginas;
  - fecha de vigencia y versión.
- Mantenimiento de NOM035_CATALOGO_ACCIONES, NOM035_NUMERALES_PERMITIDOS, NOM035_UMBRAL_COBERTURA y el catálogo de ítems y cortes, con versión y vigencia.
- Asignación de consultores. Los perfiles se asignan en «Usuarios» de Axia Plataforma (sección 11).

### 3.11 Detección de necesidades de capacitación (fila N035-16)

Atiende la interfaz con Axia CYA, sección 3. La DNC no se hace en la NOM-035: la hace Axia CYA o el cliente por otro medio. La NOM-035 solo acredita la fila.

**Cliente con Axia CYA.** La fila lee de Axia CYA, por centro, DNC_FECHA_CIERRE de la última DNC aprobada y la constancia de la consulta (totales y fechas, sin contenido). La evidencia de la fila es esa fecha más la constancia, con enlace a la DNC-1 en Axia CYA para quien tenga acceso.

**DNC hecha por otro medio (cualquier cliente).** Junto a la fila, botón «Ya la hice por otro medio: cargarla», que abre un asistente de dos pasos: 1) sube el documento; 2) indica la fecha de cierre. Se guarda en NOM035_DNC_EXTERNA con quien carga y fecha de carga. Se registra y no se valida: el sistema no revisa su contenido.

**Cuál cuenta.** Si hay DNC de Axia CYA y externa, cuenta la de fecha de cierre más reciente.

**Migración.** Las evidencias que se hayan cargado antes en N035-16 no se migran: el software todavía no opera con clientes (A3.8 de la corrida 4).

**Estados de la fila:**
- «Cumple»: la DNC que cuenta tiene fecha de cierre dentro del tope de la tabla normativa de plazos (vigente: 24 meses, NOM-035, 8.2 i) 3), contado por mes calendario con la regla de 7.2;
- «Vencida»: pasó el tope;
- «Pendiente»: no hay DNC.

**Aviso al cliente sin Axia CYA** (producto no contratado):
- Se muestra en la tarjeta de la NOM-035, en su ruta y junto a la fila N035-16, con el botón «Ya la hice por otro medio: cargarla».
- Lleva acuse de lectura (NOM035_AVISO_DNC_ACUSE: persona, fecha y hora). El acuse no cambia el estado de la fila.
- **Texto** (aprobado por el usuario el 07/12/2026; versión 1 de NOM035_AVISO_DNC_TEXTO, texto de plataforma con versión para cambiarlo sin tocar código):

  > La NOM-035-STPS-2018 (numeral 8.2, inciso i) pide detectar las necesidades de capacitación al menos cada dos años y dar a las personas trabajadoras la oportunidad de señalar las suyas. Puede hacerla con Axia CYA o por otro medio; si ya la hizo, cárguela aquí.

  Es un aviso dentro de la plataforma para el usuario de la Empresa; no es un documento que se imprima.
- No vuelve a mostrarse a la misma persona después del acuse, salvo que cambie la versión del texto.

### 3.12 Política de prevención de riesgos psicosociales (paso 2 de la ruta; N035-01 y N035-08)

Modelo y reglas completos en «NOM-035 – Modelo de política de prevención de riesgos psicosociales» (NOM035-PO), apartados B y F. Decisión del usuario (08/12/2026): la redacta la conversación de la NOM-035, Axia NOMs la genera para todo cliente, tenga o no Axia Compliance, y Axia Compliance la adopta como dueña.

- **Generación:** una por empresa, en el paso 2 de la ruta («Ten tu política de prevención»), precargada con las variables de empresa.
- **Firma:** representante legal (REP_NOMBRE, FIRMA_SELLO_EMPRESA). Cada firma crea una versión (NOM035_POLITICA_VERSION, NOM035_POLITICA_FECHA). Sin firma, N035-01 no pasa a «Cumple».
- **Carátula (v1.4):** la común de las políticas, con las reglas de la nota del apartado B del modelo: título, clave, versión, vigencia e historial en la página 1; DOC_MEMBRETE = Ninguno. Desde la versión 2 se confirma un resumen del cambio de hasta 160 caracteres (COMPLIANCE_POL_HISTORIAL).
- **Advertencia al firmar (v1.5):** si CANAL_DENUNCIAS_PLATAFORMA = Sí y COMPLIANCE_PROTOCOLO_ACUERDO_FECHA está vacía, o si no hay canal de la plataforma, avisa que no consta el protocolo acordado que la política menciona. Texto en la regla F.2 del modelo. No bloquea; queda en la bitácora.
- **Versión nueva (v1.5):** la política firmada sigue vigente hasta que se firma la siguiente; el texto corregido entra con ella y se difunde otra vez.
- **Difusión por centro (NOM035_POLITICA_DIFUSION):** al menos un medio con evidencia: portal con acuse (con Axia RH; también al alta), cartel, folleto, boletín o correo, o la evaluación NOM-035.
  - **Acuse por persona, aparte (v1.5).** Con «portal con acuse» se guarda, por persona y versión, uno de tres tipos: lectura en el portal, acuse impreso o constancia ante dos testigos (que no pueden ser su jefatura). Los tres cuentan como entregada desde su fecha, nunca hacia atrás; se muestran por separado y la constancia nunca aparece como lectura (reglas de Axia Plataforma, 4.8 bis). Con COMP-PO-035 se leen de COMPLIANCE_PO_ACUSE. **Difusión y acuse se miden por separado:** N035-08 a) depende de la difusión por centro, que es lo que pide la norma; el porcentaje de personas con acuse es informativo.
  - **Personal en instalaciones de clientes:** recibe la política con la difusión de su centro de adscripción (sección 0). Si el centro tiene personas en esa situación y todos sus medios registrados son físicos del centro (cartel o folleto), el sistema advierte, sin bloquear: «Hay personas de este centro que trabajan en instalaciones de un cliente; el cartel o folleto no les llega. Agrega el portal, el correo o una entrega impresa». Es recomendación, no requisito de la fila N035-08.
- **Enlace en «Antes de comenzar»** (3.5): con política firmada, la pantalla agrega «Antes de empezar, puede leer la política de prevención de riesgos psicosociales de la Empresa: [Leer la política].» El enlace abre la versión vigente en otra ventana, sin salir del cuestionario. Al cierre de cada evento se registra en NOM035_POLITICA_DIFUSION el medio «Evaluación NOM-035», las fechas y el número de personas que pasaron por la pantalla; no se registra quién abrió el enlace.
- **Quejas:** con CANAL_DENUNCIAS se imprime el canal; sin él, la política dice «por escrito ante Recursos Humanos» y la comisión de seguridad e higiene. Investiga el Comité de Integridad y Disciplina o, si la Empresa no lo tiene, quien designe la Dirección, sin relación con los hechos.
- **Revisión (NOM035_POLITICA_REVISION):** pendiente para RH al cerrar cada evaluación y con cada reforma de la NOM-035. Confirmar sin cambios no crea versión.
- **Axia Compliance:** la adoptó como dueña (13/12/2026). **Desde la v1.5, la condición es doble:** con LINEA_ESTADO de Axia Compliance = Activa **y** CANAL_DENUNCIAS_PLATAFORMA = Sí se genera COMP-PO-035, que tiene su propio texto completo, en lugar de NOM035-PO, y N035-01 la toma como evidencia. En cualquier otro caso se genera NOM035-PO: sin Axia Compliance, con la variante para clientes que solo tienen Axia NOMs (imprime CANAL_DENUNCIAS y «quien designe la Dirección» como investigador) o con un canal ajeno a la plataforma, aunque CANAL_DENUNCIAS tenga valor. Las dos usan NOM035_POLITICA_VERSION y NOM035_POLITICA_FECHA; nunca hay dos vigentes. Si la condición cambia después de firmar, la política firmada sigue vigente y se crea el pendiente «Firma la nueva versión de la política». Todo cambio de NOM035-PO o de su Anexo 1 se avisa a Axia Compliance. El sistema toma siempre la versión publicada, así que ninguna fila cita un número de versión.

### 3.13 Uso con Axia Compliance y sin Axia NOMs (v1.5)

Un cliente con Axia Compliance activa y sin Axia NOMs necesita algunos datos de este módulo para COMP-PO-035. Siguen siendo de la NOM-035, con la misma definición, validación y permisos:

| Dato | Para qué lo usa Axia Compliance |
|---|---|
| NOM035_RESPONSABLE | Persona responsable de la evaluación (9.2 y 9.5 de su política) |
| NOM035_CONTACTO_CANALIZACION y NOM035_CANALIZACION_DESTINO | Seguimiento de los acontecimientos traumáticos severos y de los exámenes. El contacto externo acepta antes el compromiso de confidencialidad (sección 11) |
| NOM035_VALORACION, con su constancia | Exámenes ofrecidos y su resultado (3.8 bis) |
| NOM035_BITACORA_ACCESOS | Accesos a esos datos |
| NOM035_POLITICA_VERSION, _FECHA, _DIFUSION y _REVISION | Firma, difusión por centro y revisión de la política |

- **Solo eso.** Sin Axia NOMs no hay tarjeta, ruta, evaluación, filas N035 ni EXP-035.
- **Al activarse Axia NOMs** se toman esos datos sin volver a pedirlos: el paso 1 de la ruta llega precargado para confirmar; el paso 2 aparece hecho si COMP-PO-035 está firmada; N035-01 y N035-08 a) usan sus fechas originales, y las valoraciones conservan su historial y sus accesos. Lo que falta sí se pide, por ejemplo NOM035_RESPONSABLE_CEDULA.
- **COMPLIANCE_PO_EVALUACION no cuenta como evaluación.** Es una declaración de la Empresa. No fija la fecha de la última evaluación ni da «Cumple» a N035-02, N035-03 o N035-13; se muestra a AEXIS como dato para programar la primera.
- **Al terminar Axia NOMs** con Axia Compliance activa, los datos de la tabla siguen en uso.

---

## 4. Estados

### 4.1 Persona en el evento (NOM035_ESTADO)

| Estado | Condición | Denominador |
|---|---|---|
| Invitada | Invitación enviada; no ha entrado | Sí |
| En proceso | Aceptó el aviso y no ha enviado | Sí |
| Concluida | Envió | Sí |
| Negativa | No aceptó el aviso | Sí |
| No contestó | Al cierre nunca entró | Sí |
| Incompleta | Al cierre entró y no envió | Sí |
| Justificada | Incapacidad, vacaciones o permiso durante toda la ventana; la marca RH con motivo | No |
| Baja | Dejó de trabajar antes de contestar | No |
| No seleccionada | Fuera de la muestra; contesta solo la Guía I | No, para la Guía III |

Al cierre: En proceso pasa a Incompleta; Invitada pasa a No contestó.

### 4.2 Evento

Borrador → Abierto → (Prórroga) → Cerrado → Calificado → Reporte emitido → Informe emitido → Programa adoptado o No requiere programa → Difundido. Además: Cancelado (con motivo; no cuenta para la periodicidad).

**Reapertura:** solo AEXIS, con motivo y solo si NOM035_ENVIOS está vacía.

### 4.3 Canalización

Aviso enviado → Canalizada (fecha, destino, evidencia opcional) → Valoración registrada (pendiente / con exposición comprobada / sin exposición comprobada / no acudió / no autorizó, con su constancia; v1.5).

### 4.4 Programa y acciones

- **Programa:** Borrador IA → Validado → Adoptado → En curso → Concluido. Además: Emitido no adoptado (con recordatorios).
- **Acción:** Pendiente → En curso → Concluida (solo con evidencia). Además: Vencida. Una acción que viene del canal de denuncias empieza en «Por validar» y pasa a Pendiente cuando AEXIS la valida (3.7).

### 4.5 Periodicidad (NOM035_ESTADO_PERIODICIDAD)

Al corriente · Por vencer · Vence este mes · Vence hoy · Vencida · Sin evaluación · Requiere evaluación por cambio de tramo · No aplica (≤15).

### 4.6 Documentos

Borrador → Emitido (versión) → Enviado (bitácora) · Corregido (nueva versión; la anterior se conserva).

### 4.7 Filas de la matriz

Estados comunes de la NOM-030: No aplica · Por determinar · Pendiente · En curso · Cumple · Declarada sin evidencia · Vencida · Incumplida. Una fila solo pasa a «Cumple» con evidencia vigente.

---

## 5. Reglas de cálculo

### 5.1 Guía I (GR.I)

- **Sección I:** si las 6 preguntas son «No», el cuestionario termina y el resultado es «No requiere».
- **Requiere valoración** si se cumple cualquiera de estas: al menos un «Sí» en la sección II, tres o más en la sección III, o dos o más en la sección IV.
- En otro caso, «No requiere».
- **El resultado positivo dispara T9 en el momento**, sin esperar el cierre.

### 5.2 Guías II y III

1. Cada respuesta vale de 0 a 4 según la columna «Puntaje» del catálogo (Tablas 2 y 5).
2. Las preguntas saltadas por filtro valen 0.
3. Sumas por dominio (Cdom), categoría (Ccat) y total (Cfinal), con las agrupaciones del catálogo (Tablas 3 y 6).
4. Niveles con la hoja «Cortes»: el límite inferior es inclusivo y el superior exclusivo; «muy alto» es mayor o igual a su límite.
5. Las dimensiones no tienen nivel: se muestran como puntos obtenidos frente a puntos posibles (4 por ítem).

### 5.3 Muestra (>50, NOM035_MODALIDAD = Muestra)

- n = ⌈0.9604·N / (0.0025·(N−1) + 0.9604)⌉, con N = universo a la fecha de corte. Con N = 100, n = 80.
- **Estratos:** uno por cada valor de TRAB_SEXO. La cuota de cada estrato es ⌈n × (personas del estrato ÷ N)⌉. La suma puede pasar de n.
- **Sorteo:** aleatorio simple dentro de cada estrato. Se guardan fecha y hora, semilla, universo y seleccionados (NOM035_SORTEO), de modo que se pueda reproducir.
- **Sustitución automática:** solo por baja o por justificada durante toda la ventana, con una persona del mismo estrato, registrada en NOM035_SUSTITUCIONES.

### 5.4 Resultado del centro

- **Distribución (indicador principal):** personas y porcentaje en cada nivel, para Cfinal, cada categoría y cada dominio.
- **Promedio (complementario):** promedio de los puntajes con un decimal, calificado con los mismos cortes.
- La Guía I no entra en el reporte del centro.

### 5.5 Ficha individual (contenido, en orden)

1. Encabezado «Confidencial»: Empresa, centro, guía, folio y fecha.
2. Datos de la Guía V.
3. Guía I, con canalización y valoración.
4. Cfinal en una barra con los cinco tramos.
5. Categorías.
6. Dominios, resaltados los de medio o más.
7. Dimensiones en puntos.
8. Acciones de la Tabla 4 o 7 que corresponden a su Cfinal.
9. Anexo de respuestas.
10. Método y responsable, con la leyenda «Este resultado identifica la exposición a factores de riesgo psicosocial; no es un diagnóstico médico ni psicológico».

La ficha no compara ni ordena personas.

### 5.6 Reporte del centro (niveles)

| Nivel | Contenido | Cálculo |
|---|---|---|
| 0 | Resumen ejecutivo | NOM035_HALLAZGOS: tres hallazgos y tres focos, con cifras del sistema |
| 1 | Resultado general | Distribución y promedio de Cfinal |
| 2 | Categorías | Distribución y promedio por categoría |
| 3 | Dominios | Ordenados de mayor a menor por porcentaje en alto o muy alto |
| 4 | Dimensiones | NOM035_DIMENSIONES_PCT = promedio de puntos ÷ puntos posibles; **solo con el total del centro** |
| 5 | Preguntas críticas | NOM035_PREGUNTAS_CRITICAS: en dominios en alerta, ítems ordenados por porcentaje de respuestas de 3 o 4 puntos (ya invertidas); **solo con el total del centro** |
| 6 | Segmentación | NOM035_MAPA_GRUPOS: por grupo y dominio, porcentaje en medio o más |
| 7 | Focos y prioridades | NOM035_FOCOS: gravedad (porcentaje en alto o muy alto) y alcance (personas del grupo). Cuadrantes cortados en la mediana de los focos del propio centro: atender ya, focalizar, prevenir en todo el grupo, vigilar |
| 8 | Comparativo | NOM035_COMPARATIVO: cambio por dominio frente a la evaluación anterior del centro; automático si existe |
| 9 | Del hallazgo a la acción | Cada foco con su acción del programa |
| Anexo | Método y participación | Participación, faltantes por motivo, glosario |

Reglas del reporte:
- **Vista de empresa (NOM035_VISTA_EMPRESA):** centros contra dominios. AEXIS la decide en cada evento, con una casilla dentro del reporte al emitirlo; no es una opción de configuración (corrida 2).
- **Títulos de las gráficas:** los arma el sistema con sus propias cifras (por ejemplo, «el 32 % del personal está en nivel medio o superior»).
- **Colores:** escala de cinco tonos, del más claro al más intenso, siempre con el nombre del nivel escrito. Sin gráficas de pastel ni 3D. Las gráficas se imprimen igual que en pantalla.
- **Dos versiones:** la de AEXIS muestra todos los grupos; la de la Empresa, solo los que cumplen el mínimo (5.7).
- **Destinatarios:** el reporte completo lo reciben la Dirección y RH por la bitácora. Cada jefatura ve solo su área, y solo si cumple el mínimo.
- **El informe 7.7 anexa solo los niveles 1 a 3.**

### 5.7 Protecciones de grupo

- **Grupos:** área, puesto, tipo de puesto, turno, tipo de jornada, antigüedad, sexo y rango de edad.
- Un grupo con menos de NOM035_GRUPO_MIN respuestas no se muestra.
- **Regla contra la resta:** si queda oculto un solo grupo, se oculta también el siguiente más chico, o ambos se juntan en «Otros» si así suman el mínimo.
- No se cruzan dos cortes si el cruce deja grupos por debajo del mínimo.
- La versión para el personal no lleva cortes por grupo.

### 5.8 Cobertura

| Caso | Regla |
|---|---|
| Centro de 16 a 50 | Si las Concluidas quedan por debajo de NOM035_UMBRAL_COBERTURA, se avisa a AEXIS antes de calificar |
| Más de 50, todo el personal | Si las Concluidas son menos que el n de la Ecuación 1, se avisa a AEXIS y el informe lo declara |
| Más de 50, muestra | Si un estrato no llega a su cuota, no se puede cerrar como «muestra completa». AEXIS elige entre prórroga, sorteo complementario o «muestra incompleta» con motivo |

---

## 6. Validaciones

### 6.1 Requisitos para abrir el evento (bloquean)

1. NOM035_PLANTILLA_CONFIRMADA = Sí.
2. Aviso de la evaluación completo (PATRON_RAZON_SOCIAL, PATRON_DOMICILIO, AVISO_CORREO_DATOS) y NOM035_AVISO_VERSION vigente.
3. NOM035_RESPONSABLE y NOM035_CONTACTO_DUDAS designados.
4. NOM035_CANALIZACION_DESTINO y NOM035_CONTACTO_CANALIZACION configurados.
5. Cada persona del universo tiene TRAB_EMAIL, TRAB_TELEFONO u hoja impresa.
6. Con muestra: sorteo realizado.
7. NOM035_HONORARIOS_ALERTA revisada: si alguien aparece con tipo de contratación «Honorarios», AEXIS lo confirma o lo excluye.

**Advertencias, sin bloqueo:** falta la política de prevención firmada (3.12); ya existe una evaluación dentro de NOM035_PERIODO_MESES (queda como evaluación anticipada).

### 6.2 Aplicación

- Sin aceptación del aviso no se habilita ningún cuestionario.
- No se envía con preguntas sin contestar.
- No se califica lo que no se envió.

### 6.3 Informe

No se emite sin NOM035_INFORME_ACTIVIDADES. Los centros de 15 o menos no generan informe ni programa.

### 6.4 Programa (antes de mostrar el borrador a AEXIS y antes de la adopción)

1. Está el contenido mínimo del nivel más alto (filas «Contenido mínimo» del catálogo):
   - medio: M01, M02 y M03;
   - alto: además M04, M05 y M06 como recomendada;
   - muy alto: M06 obligatoria.
2. Cada dominio en alerta tiene al menos una acción.
3. Todos los numerales citados están en NOM035_NUMERALES_PERMITIDOS.
4. No aparece ningún nombre de la plantilla ni ningún grupo por debajo del mínimo.
5. No hay acciones fuera del catálogo.
6. No se emite sin NOM035_FIRMANTE_PROGRAMA, y no se adopta sin la firma de la Dirección.

### 6.5 Difusión

Para marcar «difundido» se necesita al menos un medio con evidencia en NOM035_DIFUSION.

### 6.6 Acciones

Una acción solo llega a «Concluida» con evidencia adjunta.

---

## 7. Plazos, periodicidades y alertas

### 7.1 Parámetros

| Variable | Valor por omisión | Unidad | Naturaleza |
|---|---|---|---|
| NOM035_PERIODO_MESES | 24 (validación: ≤ 24) | Meses calendario (C16) | 7.9 |
| NOM035_ALERTA_MESES | 3 y 1 | Meses calendario | Interno |
| NOM035_GRUPO_MIN | 5 (validación: ≥ 5) | Respuestas | Interno |
| NOM035_UMBRAL_COBERTURA | 80 | Porcentaje | Criterio de AEXIS (plataforma, con vigencia) |
| NOM035_DIAS_CANALIZACION | 3 (aprobado 02/12/2026) | Días naturales | Interno; también rige el recordatorio de adopción del programa |
| NOM035_DIAS_AJUSTE_TRAMO | 30 (aprobado 02/12/2026) | Días naturales, desde la fecha del cambio de tramo hasta el cierre de la ventana de la evaluación | Interno, sin valor legal (C18) |
| NOM035_ACCESO_DIAS | 7 (aprobado 02/12/2026) | Días naturales | Vigencia del acceso de la Guía I individual |
| Ventana del evento | La fija AEXIS en cada evento | Fechas | Interno |
| NOM035_RECORDATORIOS | Mitad de la ventana, tres días antes y víspera; más envíos manuales | Días | Interno |
| Conservación | 5 años desde la conclusión de cada evaluación | Años | Criterio de AEXIS, no plazo legal |

Los plazos internos se cuentan en días naturales; las periodicidades, por mes calendario (7.2).

### 7.2 Regla de mes calendario (C16) para el 7.9

- **Ancla:** NOM035_ULTIMA_EVALUACION_FECHA = fecha de cierre de la ventana de la última evaluación completa del centro (NOM035_ULTIMA_EVALUACION_MES = su mes).
- **Vencimiento:** el último día del mes ancla + NOM035_PERIODO_MESES (NOM035_PROXIMA_EVALUACION_MES).
- **Día exacto:** la misma fecha del mes de vencimiento (o el último día del mes, si ese día no existe). Ese día se emite «vence hoy», con la advertencia de que, contado por días, el plazo se excede al día siguiente.
- Una evaluación anticipada mueve el ancla. Un evento cancelado no cuenta.
- Si el centro baja a 15 o menos, el plazo se detiene mientras siga en ese tramo.

### 7.3 Avisos

| Qué | Cuándo | A quién |
|---|---|---|
| Por vencer | NOM035_ALERTA_MESES antes del mes de vencimiento | AEXIS, RH |
| Vence este mes | Primer día del mes de vencimiento | AEXIS, RH; también Dirección si no hay evento abierto |
| Vence hoy | Día exacto | AEXIS, RH, Dirección |
| Vencida | Al terminar el mes de vencimiento sin evaluación cerrada; luego cada mes | AEXIS, RH, Dirección |
| Sin evaluación | Centro nuevo de 16 o más, o centro que pasa de 15 a 16 o más: inmediato; después, al vencer NOM035_DIAS_AJUSTE_TRAMO | AEXIS, RH |
| Requiere evaluación por cambio de tramo | Centro que pasa de 50 a más de 50 (criterio de AEXIS, más estricto que la NOM): inmediato; después, mensual hasta cerrar una evaluación con la Guía III; advertencia al vencer NOM035_DIAS_AJUSTE_TRAMO | AEXIS, RH |
| Centro que baja a 15 o menos | Al confirmarse el tramo | AEXIS, RH |
| Recordatorios a personas | NOM035_RECORDATORIOS, en horario hábil del centro | Invitadas y En proceso |
| Aviso de valoración clínica | En el momento del resultado positivo | Cada persona de NOM035_CONTACTO_CANALIZACION (hasta tres) y AEXIS, por perfil (consultor asignado y Administración AEXIS; tipo registrado en NOTIF_TIPO). AEXIS_CORREO_ALERTAS no existe: rige sobre el «Flujo», apartados 7 y 8 (T9) |
| Canalización sin registrar | Cada NOM035_DIAS_CANALIZACION días | Contacto de canalización; AEXIS ve las vencidas |
| Programa no adoptado | Cada NOM035_DIAS_CANALIZACION días | Dirección, RH, AEXIS |
| Acción por vencer o vencida | Antes del término y al vencer | Responsable de la acción y responsable general |
| Evaluación posterior | En NOM035_EVALUACION_POSTERIOR_FECHA | AEXIS |
| Contacto de canalización que es jefe directo de una persona con Guía I positiva | Al generarse el aviso; se revisa por cada contacto. Si es jefe directo, ese contacto no recibe el aviso de esa persona cuando hay otro contacto que no lo es | AEXIS |
| Negativa al aviso | Al registrarse | AEXIS y RH (sin respuestas) |
| DNC por vencer, vence este mes, vence hoy y vencida (fila N035-16) | Mismas reglas de 7.2 y de las filas «Por vencer» a «Vencida» de esta tabla, contra el tope de la DNC. Solo cuando la DNC que cuenta es externa o el cliente no tiene Axia CYA; con Axia CYA, los avisos los da Axia CYA | RH, AEXIS |
| Revisa la política de prevención | Al cerrar cada evaluación y al publicarse una reforma de la NOM-035 | RH |

**Cambio de tramo.** El estado aparece el día del cambio y NOM035_DIAS_AJUSTE_TRAMO corre desde esa fecha. Se cumple con el **cierre de la ventana** de la nueva evaluación, no con el informe. Si durante el plazo el centro vuelve a su tramo anterior, el requerimiento se cancela solo y queda registrado; así una alta o baja de un día no deja un pendiente.

---

## 8. Plan anual de cumplimiento

El plan es común a todo el software y lo diseña Axia Plataforma. Esta sección define qué aporta la NOM-035.

### 8.1 Reglas

1. Entran las filas N035 del centro en estado Pendiente, Por determinar, Vencida, Incumplida o Declarada sin evidencia, más la evaluación por cambio de tramo.
2. **No entran:**
   - las canalizaciones y valoraciones (5.5 y 5.6): son inmediatas y tratan datos sensibles;
   - las acciones del programa que van en tiempo, porque tienen sus propias fechas.
3. El cliente elige libremente el mes de regularización.
4. Si el mes elegido rebasa un plazo de la tabla 8.2, el sistema advierte sin bloquear: «El mes elegido rebasa el plazo que fija la norma; mientras tanto hay incumplimiento sancionable».
5. El plan no cambia el estado de la fila ni detiene los avisos.
6. El plan no se imprime en ningún documento ni en EXP-035.

### 8.2 Pendientes y referencia para la advertencia

| Fila | Pendiente | Referencia para advertir |
|---|---|---|
| N035-02 / N035-03 | Centro de 16 o más sin evaluación | La NOM no fija plazo de inicio; la obligación es vigente. Cualquier mes genera la advertencia; NOM035_DIAS_AJUSTE_TRAMO se muestra como referencia interna |
| N035-13 | Evaluación vencida | Vencimiento por mes calendario (7.2) |
| Cambio de tramo a más de 50 | Evaluación con Guía III | Plazo interno NOM035_DIAS_AJUSTE_TRAMO (criterio de AEXIS; la NOM no lo exige) |
| N035-15 | Programa exigido y no adoptado | Vigente desde el informe: cualquier mes genera la advertencia |
| N035-07 | Difusión de resultados pendiente | La NOM no fija plazo; cualquier mes posterior al informe genera la advertencia |
| N035-11 / N035-12 | Informe no emitido o sin contacto de consulta | Vigente desde el cierre |
| N035-01, N035-08 | Política sin firmar o sin difusión en el centro | Vigentes: cualquier mes genera la advertencia. Se regularizan en el paso 2 de la ruta (3.12) |
| N035-14 | Mecanismo de quejas | Vigente: cualquier mes genera la advertencia. Se regulariza activando el canal de la plataforma (Axia Compliance o su variante para clientes que solo tienen Axia NOMs) o cargando la evidencia de un mecanismo propio |
| N035-16 | DNC pendiente o vencida | Vencida: el tope de la DNC por mes calendario (3.11). Pendiente: la obligación es vigente; cualquier mes genera la advertencia. Se regulariza con Axia CYA o cargando una DNC hecha por otro medio |

---

## 9. IA (borradores)

Lineamientos completos en «Informe de resultados y programa de intervención», apartado 3.

**Qué redacta:**
- NOM035_CONCLUSIONES (inciso f del informe);
- NOM035_RECOMENDACIONES (inciso g);
- el alcance y la tabla de acciones del programa;
- NOM035_PROGRAMA_RESUMEN.

**Datos que recibe:** solo el reporte en su versión para la Empresa, NOM035_NIVEL_MAX_CENTRO, NOM035_DOMINIOS_ALERTA, los grupos que cumplen el mínimo, la actividad del centro (CENTRO_ACTIVIDAD; si está vacía, PATRON_ACTIVIDAD), NOM035_INFORME_ACTIVIDADES, el catálogo de acciones y el programa anterior con su avance.

**Datos que nunca recibe:** respuestas, fichas individuales, resultados de la Guía I, NOM035_VALORACION, nombres y grupos por debajo del mínimo.

**Selección de acciones del catálogo:**
- siempre, el contenido mínimo del nivel máximo;
- las acciones generales de cada dominio en medio o más;
- las marcadas «la dimensión destaca», solo si su dimensión supera el promedio de las dimensiones de su dominio;
- las «Solo III», nunca en centros de 16 a 50;
- el tercer nivel, como regla general y sin nombres.

**Reglas de salida:**
- no escribe cifras: las pone el sistema;
- fechas como plazos relativos y responsables como funciones;
- sin lenguaje clínico, sin marcas de proveedores ni costos;
- cada acción lleva su fundamento y su carácter (obligatoria o recomendada).

**Trazabilidad:** se guarda el borrador original (NOM035_IA_BORRADOR). AEXIS aprueba todo antes de emitir.

---

## 10. Integraciones

| Con | Qué |
|---|---|
| NOM-030 | El resultado se integra al diagnóstico (7.6) con las variables de la sección 10.1. NOM035_PROGRAMA_VIGENTE y NOM035_PROGRAMA_FECHA alimentan su programa. La acción D01 remite el dominio «Condiciones en el ambiente de trabajo» a su diagnóstico y programa |
| NOM-019 | La acción D02 pide a la comisión revisar en su recorrido las condiciones del ambiente de trabajo de las áreas señaladas (4.13, 9.5, 9.12); la comisión no evalúa factores psicosociales. **Recepción (P10):** una CSH_CANALIZACION de tipo «acontecimiento traumático severo» crea una tarea para NOM035_RESPONSABLE, que abre la Guía I individual si la persona está identificada. La comisión conserva solo folio y fecha |
| NOM-037 | **Recepción de AV-1 (6.5).** Un NOM037_AVISO de tipo AV-1 con NOM037_AVISO_TIPO = «Acontecimiento traumático severo» funciona igual que una CSH_CANALIZACION de ese tipo: crea la tarea «Atiende el aviso de [persona]» para NOM035_RESPONSABLE, que abre la Guía I individual de esa persona con NOM035_GUIA1_MOTIVO = «Aviso de teletrabajo (AV-1)». La persona siempre está identificada, porque el aviso es suyo. Reglas: (1) la descripción (NOM037_AVISO_DESCRIPCION) la ve completa solo el responsable de la NOM-035 (y NOM037_RESPONSABLE, como dice el modelo de la NOM-037); la NOM-035 no la copia: la tarea la muestra desde el aviso; (2) el pendiente no dice el tipo de aviso ni el hecho, y la comisión solo ve que existe el aviso, con fecha y nombre (NOM-037, 2.2, regla 2); (3) la tarea no tiene fecha límite (NOM-037, 3.2); la Guía I individual sigue las reglas de siempre (NOM035_ACCESO_DIAS, T11 y, si resulta positiva, T9 y canalización); (4) si la persona ya contestó la Guía I por el mismo hecho, el responsable cierra la tarea con «Ya atendido» sin abrir otra; (5) no entra en EXP-035 ni en EXP-037, salvo el conteo de canalizaciones de 13.2, punto 9 |
| Axia Compliance | Adopta como dueña la política NOM035-PO; COMP-PO-035, con texto completo, se genera en su lugar con Axia Compliance activa y CANAL_DENUNCIAS_PLATAFORMA = Sí (3.12; v1.5). Sin Axia NOMs, usa los datos de 3.13. **Mecanismo de quejas** (8.1 b, 5.7 d): CANAL_DENUNCIAS es el nombre canónico (COMPLIANCE_MEDIO_QUEJAS es su equivalencia); el canal de la plataforma (CANAL_DENUNCIAS_PLATAFORMA = Sí) cubre tanto a quien tiene Axia Compliance como a quien solo tiene Axia NOMs, con la variante de Axia Compliance (formato de queja VII.4.3 y variante VII.4.4; investiga quien designe la Dirección). Protocolo de violencia laboral (8.2 g 2) y lineamiento contra la discriminación (8.2 a 2), también en la variante. **Evidencia común** (encargo del 15/12/2026): la matriz lee los estados de CMP-CP-01 a CMP-CP-03 (sección 14). **Ruta de entorno:** sus propuestas de acciones se cargan en el programa del centro sin datos del folio y con validación de AEXIS (3.7; decisión del usuario del 18/12/2026). **Políticas que apoyan el capítulo 8** (v1.4): COMP-TF, COMP-PF y COMP-PA se muestran como evidencia en N035-04 y en las acciones que atienden (sección 14). Las quejas de violencia que originen exámenes del 5.6 se registran en NOM035_VALORACION con origen «violencia laboral» |
| Axia CYA | Acciones de capacitación y sensibilización del programa (fila CAP-035-01, 10.2). Recibe de Axia CYA DNC_FECHA_CIERRE y la constancia de la consulta para la fila N035-16 (3.11). Entrega a Axia CYA, para su DNC, NOM035_RESULTADOS_DNC (10.2) |
| Axia RH | PERSONA_CENTRO_HISTORIAL, CENTRO_PLANTILLA_NUM y CENTRO_ACTIVIDAD; organigrama y turnos para la segmentación. Acuse de la política en el portal y entrega al alta. Destino de acciones: perfiles de puesto, jornada, permisos, contratos. RIT: medidas por no participar, nunca por la negativa al aviso |
| Axia Plataforma | Usuario maestro, AEXIS_MEMBRETE, perfiles, DATOS_SENSIBLES_ACCESO y bitácora inalterable, notificaciones y tareas programadas, correo de dominio neutro, SMS o mensajería, códigos de un solo uso, motor de gráficas imprimibles, motor de IA, plan anual de cumplimiento |

### 10.1 Datos que la NOM-035 entrega a la NOM-030 (C22)

Variables derivadas por centro, con los nombres que ya usa la especificación de la NOM-030 (apartado de factores psicosociales de NOM030-DX). Solo son agregados del centro; la NOM-030 nunca recibe datos individuales ni resultados de la Guía I.

| Variable | Tipo | Regla |
|---|---|---|
| Evento fuente | — | El último evento del centro con Guía II o III en estado «Reporte emitido» o posterior. Antes de que AEXIS emita el reporte, nada pasa a la NOM-030 |
| NOM035_EVALUACION_VIGENTE | Sí / No | Sí si existe evento fuente, NOM035_ESTADO_PERIODICIDAD es Al corriente, Por vencer, Vence este mes o Vence hoy, y NOM035_CONCLUIDAS_NUM ≥ NOM035_GRUPO_MIN. En otro caso, No (incluidos los centros de 15 o menos, que no hacen esta evaluación) |
| NOM035_FECHA_EVALUACION | Fecha | Igual a NOM035_ULTIMA_EVALUACION_FECHA (cierre de la ventana del evento fuente) |
| NOM035_NIVEL | Lista de cinco filas | Nulo o despreciable, Bajo, Medio, Alto, Muy alto, en ese orden |
| NOM035_PROPORCION | Porcentaje por fila, sin decimales; el redondeo se ajusta por mayor residuo para que las cinco filas sumen 100 | Distribución de Cfinal del evento fuente (5.4): personas Concluidas en cada nivel ÷ NOM035_CONCLUIDAS_NUM. Es la misma distribución de NOM035_TABLA_GENERAL |

Si NOM035_EVALUACION_VIGENTE = No, el diagnóstico de la NOM-030 omite el apartado, como ya prevé su especificación.

### 10.2 Datos que la NOM-035 entrega a Axia CYA (interfaz, secciones 1 y 2)

**Resultados por área para la DNC (NOM035_RESULTADOS_DNC).** Derivada por centro y área, de solo lectura, que Axia CYA consulta al abrir cada DNC con su fecha de corte.

| Regla | Detalle |
|---|---|
| Evento fuente | El mismo de 10.1. Solo si NOM035_EVALUACION_VIGENTE = Sí; si no, «sin dato» |
| Qué se marca | CAP_RELACIONADA (Sí / No), columna nueva del catálogo de ítems y cortes, por dominio y por dimensión. La mantiene AEXIS con versión y vigencia |
| Por área | Para cada **dominio** con CAP_RELACIONADA = Sí: porcentaje de personas del área en nivel medio o más. Es el mismo dato de NOM035_MAPA_GRUPOS en su versión para la Empresa |
| Por centro | Para cada **dimensión** con CAP_RELACIONADA = Sí, el valor es NOM035_DIMENSIONES_PCT del centro: promedio de puntos obtenidos entre puntos posibles, en porcentaje. **No lleva nivel.** Las dimensiones no tienen nivel ni se segmentan por grupo (5.2 y 5.6, nivel 4), así que no se entregan por área (A3.6 de la corrida 4; interfaz v1.4, sección 2 (3)) |
| Protecciones | Las de 5.7: solo áreas con al menos NOM035_GRUPO_MIN respuestas, regla contra la resta y sin cruces. Nunca respuestas, fichas, Guía I, NOM035_VALORACION ni grupos bajo el mínimo (C24) |
| Sin nombres | Solo área, dominio o dimensión, porcentaje y fecha del evento fuente |

**Carga inicial de CAP_RELACIONADA** (confirmada por AEXIS el 08/12/2026; AEXIS la mantiene con versión y vigencia):
- Dimensión «Limitada o inexistente capacitación» (Guías II y III): Sí.
- Dominios «Carga de trabajo», «Falta de control sobre el trabajo», «Liderazgo», «Relaciones en el trabajo» y «Violencia» (Guías II y III): Sí. Son los dominios cuyas acciones del catálogo incluyen capacitación o sensibilización (D06, D10, D16, D26, D27 y D28).
- Los demás: No.

**Fila de la NOM-035 en MATRIZ_CAPACITACION_NOM** (interfaz, 1.2). Se entrega con esta especificación:

| CAP_ID | NOM y numeral | Tema | Subclave | Destinatarios | Al ingreso | Periodicidad | Por evento | Modalidad | Evidencia | Fila |
|---|---|---|---|---|---|---|---|---|---|---|
| CAP-035-01 | NOM-035, capítulo 8 | Acciones de capacitación y sensibilización del programa de intervención | Acción del catálogo de la NOM-035: M05, D06, D10, D16, D26, D27 y **D28** | Áreas del alcance del programa adoptado (NOM035_PROGRAMA_ALCANCE: todo el centro o lista de áreas) | No | — (las fija el programa) | Programa adoptado o actualizado | Según la acción | Evidencias del programa | N035-04 |

Se agrega D28 a la carga de Cerebro: «Establecer o revisar el procedimiento de actuación y seguimiento ante violencia laboral, y **capacitar a quien lo aplica**» (8.2 g) 2) también es capacitación. La DNC de la fila N035-16 no es una capacitación y no lleva fila en la matriz.

---

## 11. Privacidad y accesos

Matriz completa: «Matriz de permisos por perfil». La configuración general de perfiles de la familia la define Axia Plataforma («Usuarios y perfiles»); esta matriz es el insumo de la NOM-035.

**Reglas fijas** (no ajustables por configuración):
- Respuestas, fichas individuales, el reporte con todos los grupos, la bitácora de envíos y el registro de accesos son solo de AEXIS. Salen a otra persona solo por la bitácora.
- La Empresa ve estados de las personas, nunca respuestas.
- Las jefaturas no ven quién falta por contestar. Ven el reporte solo de su área, y solo si cumple el mínimo.
- Resultado de la Guía I, canalización y NOM035_VALORACION, incluidas la constancia de que no autorizó el examen y su conteo: solo AEXIS y el contacto de canalización. Nunca se usa para evaluar, sancionar ni decidir sobre el trabajo de la persona (v1.5).
- **NOM035_BITACORA_ACCESOS:** quién abrió o descargó, con qué perfil, qué dato y cuándo. Cubre fichas, reporte completo, canalizaciones y valoraciones. Es inalterable.
- Datos sensibles a DATOS_SENSIBLES_ACCESO: respuestas, ficha individual, resultado de la Guía I y NOM035_VALORACION.

**Perfiles:**
- AEXIS: administración y responsable asignado;
- de la Empresa: Recursos Humanos, Dirección, Jefatura, Contacto de canalización, Responsable de acción, Validador de salud;
- Persona Trabajadora;
- una persona puede tener varios perfiles.

**Asignación (v1.2, corrida 2):** los perfiles los asigna Axia Plataforma en «Usuarios», con su catálogo común; la NOM-035 ya no tiene casillas de perfiles (se elimina NOM035_PERFILES). La jefatura sale del organigrama. El contacto de canalización se asigna al elegirlo en el paso 1 de la ruta (3.1); el validador de salud, al validar el programa (3.7); el responsable de acción, al asignar la acción. Las reglas fijas de arriba no cambian.

**Contactos de canalización (hasta tres).** Cada uno ve solo lo que esta sección permite al perfil y cada acceso queda en NOM035_BITACORA_ACCESOS. El contacto externo entra con usuario temporal de Axia Plataforma, que se desactiva al quitarlo de la lista.

**Compromiso de confidencialidad del contacto externo** (medida de protección de la Empresa, no obligación de la NOM; aprobada por el usuario el 06/12/2026):
- En su primer acceso, antes de ver cualquier dato, el contacto externo marca esta casilla:

  > ☐ Acepto que la información a la que tendré acceso sobre personas trabajadoras de {{PATRON_RAZON_SOCIAL}}, incluido que alguna requiera valoración o atención, es confidencial y contiene datos personales sensibles. Me obligo a usarla solo para canalizar y dar seguimiento a esa atención; a no comunicarla a nadie más que a la institución o profesional que la brinde y al responsable de la evaluación; a no guardar copias fuera de esta plataforma, y a avisar de inmediato a la Empresa de cualquier acceso o uso no autorizado. Esta obligación continúa aunque deje de ser contacto.

- Se registra en NOM035_CONFIDENCIALIDAD_ACEPTACION (persona, fecha y hora, versión del texto). Una nueva versión del texto se vuelve a pedir en el siguiente acceso.
- Sin aceptación, el contacto queda inactivo: no recibe T9 ni T10 y no ve ningún dato. Los avisos van a los demás contactos y a AEXIS. Si es el único contacto, AEXIS recibe la alerta y atiende la canalización.
- No se pide al personal interno.

---

## 12. Textos

Se programan **literalmente** desde los documentos aprobados, sin corregir la redacción:

| Textos | Fuente |
|---|---|
| Aviso de privacidad de la evaluación, casilla, «Antes de comenzar», constancias de aceptación y de negativa | «Aviso de privacidad para la evaluación…» |
| Constancia de plantilla, formulario de actualización y aviso breve | «Carga de plantilla, constancia y actualización de datos», apartados 4, 5 y 7 |
| Ítems, instrucciones de bloque, opciones y puntajes de las Guías I, II y III; cortes | Hoja «Catálogo de ítems», pestañas «Ítems» y «Cortes» |
| Ficha de la Guía V (campos y opciones) | «Ficha de la Guía V y reglas de calificación», apartado 1 |
| T1 a T12 | «Flujo de la evaluación y textos del sistema», apartado 8 |
| Versión para las personas trabajadoras | «Ficha individual, reporte del centro y versión para el personal», apartado 3 |
| Informe 7.7 | «Informe de resultados y programa de intervención», apartado 1. En el inciso a), la actividad del centro es CENTRO_ACTIVIDAD; si está vacía, PATRON_ACTIVIDAD |
| Acciones del programa | Hoja «Catálogo de acciones por dominio» |
| Compromiso de confidencialidad del contacto externo | Esta especificación, sección 11 |
| Aviso de la DNC al cliente sin Axia CYA | Esta especificación, 3.11 |
| Política de prevención (NOM035-PO) y la línea de «Antes de comenzar» | «NOM-035 – Modelo de política de prevención de riesgos psicosociales», apartados B y F.3 bis |
| Correo de NOM035_ENVIOS | Esta especificación, 3.6 |
| Constancia de que la persona no autorizó un examen o evaluación (NOM035-NA) | Esta especificación, 3.8 bis (texto aprobado por el usuario para COMP-PO-035 el 27/12/2026) |
| Advertencia al firmar la política sin protocolo acordado | Modelo NOM035-PO, regla F.2 |
| Advertencia de difusión para personal en instalaciones de clientes | Esta especificación, 3.12 |

Para el repositorio: el Cerebro exporta esos documentos y hojas como anexos de textos de esta especificación.

---

## 13. Documentos

### 13.1 Catálogo

| Clave | Documento | Se genera | Membrete | A nombre de |
|---|---|---|---|---|
| NOM035-PO | Política de prevención de riesgos psicosociales | Paso 2 de la ruta; nueva versión con cada firma | No | La Empresa (firma el representante legal) |
| NOM035-AV | Aviso de privacidad de la evaluación | Por versión (NOM035_AVISO_VERSION) | No | La Empresa (responsable); AEXIS como encargada, sin nombrarla |
| NOM035-CA / NOM035-CN | Constancia de aceptación / de negativa | Por persona | No | Sistema |
| NOM035-NA | Constancia de que no autorizó un examen o evaluación (v1.5) | Al marcar «No autorizó» en NOM035_VALORACION | No | Sistema |
| NOM035-CP | Constancia de plantilla | Por centro y evento | No | La Empresa |
| NOM035-AB | Aviso breve de actualización | Modalidad 2 sin aviso propio | No | La Empresa |
| NOM035-ST | Constancia del sorteo | Muestra | No | Sistema |
| NOM035-CC | Constancia de cierre | Cierre | No | Sistema |
| NOM035-FI | Ficha individual | A demanda de AEXIS | **AEXIS_MEMBRETE** | AEXIS |
| NOM035-RC | Reporte del centro (versiones AEXIS y Empresa) | Tras la calificación | **AEXIS_MEMBRETE** | AEXIS |
| NOM035-IN | Informe 7.7 (anexo: niveles 1 a 3) | Tras el reporte; centros de 16 o más | **AEXIS_MEMBRETE** | AEXIS (firma el responsable) |
| NOM035-PR | Programa 8.4 o «Acciones recomendadas» | Tras el informe | No | La Empresa (firma la Dirección) |
| NOM035-VP | Versión para el personal | Tras el programa o sin programa | No | La Empresa |
| T1 a T12 | Mensajes | Según el flujo | No | NOM035_REMITENTE (= NOTIF_REMITENTE_NOMBRE) |
| EXP-035 | Expediente de inspección | A petición | No | Sistema |

- Cada documento guarda NOM035_DOC_VERSION y, si lleva membrete, NOM035_MEMBRETE_VERSION. Un membrete nuevo no cambia los documentos ya emitidos.
- **Conservación:** 5 años desde la conclusión de cada evaluación. El sistema no borra en automático: marca «Conservación cumplida». Las versiones de la política y su difusión se conservan mientras estén vigentes y 5 años después de sustituirse.
- **Evidencia de la DNC** (constancia recibida de Axia CYA o NOM035_DNC_EXTERNA): al menos un año (NOM-035, 10.4), en la tabla transversal de conservación. Mientras no exista esa tabla, se aplica el mismo criterio de 5 años, que lo cubre.

### 13.2 Orden de EXP-035

1. Política de prevención vigente firmada (NOM035-PO o la de Axia Compliance) y su registro de difusión en el centro.
2. Constancia de plantilla.
3. Relación de invitaciones y recordatorios por persona (NOM035_INVITACION_FECHAS), sin respuestas.
4. Constancia de cierre.
5. Informe 7.7 con su anexo.
6. Programa adoptado, avance de cada acción y evidencias.
7. Constancia de la detección de necesidades de capacitación: la DNC que da «Cumple» a la fila N035-16, con su fecha de cierre y, si es de Axia CYA, la constancia de la consulta (totales y fechas); si es externa, el documento cargado. Sin respuestas ni resultados individuales. Si la fila no está en «Cumple», el punto dice «Sin detección vigente».
8. Registro de difusión (NOM035_DIFUSION) y versión para el personal.
9. Guía I: solo el número de canalizaciones registradas.

**Nunca se incluyen:** respuestas, fichas, el reporte completo, el registro del 5.8 c) ni las constancias NOM035-NA. El registro del 5.8 c) se muestra en consulta al inspector. De las constancias, si la autoridad pregunta por el 5.6, el contacto de canalización o AEXIS informan solo el número (v1.5).

---

## 14. Matriz de obligaciones (carga inicial)

| Fila | Numeral | Obligación | Aplica | Evidencia que da «Cumple» |
|---|---|---|---|---|
| N035-01 | 5.1 | Política de prevención | Todos | Política vigente firmada: NOM035-PO o COMP-PO-035. El protocolo de Axia Compliance no sustituye a la política (ver nota) |
| N035-02 | 5.2, 7.1 a, 7.2 | Identificación y análisis | 16-50 | Evaluación cerrada con Guía II dentro de la periodicidad |
| N035-03 | 5.3, 7.1 b, 7.2, 7.3 | Identificación, análisis y evaluación del entorno | >50 | Evaluación cerrada con Guía III dentro de la periodicidad |
| N035-04 | 5.4, 8.1, 8.2 | Medidas de prevención y control | Todos | Acciones del capítulo 8 registradas (incluidas las que vienen de la ruta de entorno, 3.7); con programa exigido, programa adoptado y al corriente. Con canal de la plataforma, CMP-CP-01 (protocolo acordado) se muestra como evidencia del 8.2 g) 2. Con Axia Compliance activa, también las políticas de trabajo flexible, fatiga y puertas abiertas (ver «Políticas de Axia Compliance que apoyan el capítulo 8»; v1.4) |
| N035-05 | 5.5 | Identificación de acontecimientos traumáticos severos y canalización | Todos | Guía I aplicada en el último evento y canalizaciones registradas dentro de NOM035_DIAS_CANALIZACION |
| N035-06 | 5.6; en centros de hasta 15 personas, Reglamento Federal de Seguridad y Salud en el Trabajo, art. 43, frac. IV | Exámenes y evaluaciones cuando proceda | Todos (cuando ocurra) | NOM035_VALORACION registrada para cada caso: realizada, con quién la practicó, o «No autorizó», con su constancia (3.8 bis; v1.5). «Pendiente» deja la fila «En curso». Quien ve la fila sin ser AEXIS ni contacto de canalización solo ve su estado |
| N035-07 | 5.7 e, f | Difusión de resultados y de posibles alteraciones a la salud | 16 o más | Versión para el personal con difusión y evidencia |
| N035-08 | 5.7 a a d | Difusión de política, medidas y mecanismos | Todos | a) difusión de la política en el centro (NOM035_POLITICA_DIFUSION); b) y d), con canal de la plataforma: CMP-CP-02 (protocolo difundido con firma) y CMP-CP-03 (procedimiento del canal difundido) en «Cumple»; sin canal de la plataforma, evidencia cargada; c) difusión de las medidas del programa, cuando lo hay (NOM035_DIFUSION). El porcentaje de personas con acuse de la política se muestra aparte y no cambia el estado (3.12; v1.5) |
| N035-09 | 5.8; el c) en centros de hasta 15 personas, Reglamento, art. 43, frac. VI | Registros a), b) y c) | a y b: 16 o más; c: todos | Vista de registros del 5.8 completa |
| N035-10 | 7.6 | Integración al diagnóstico de la NOM-030 | 16 o más | Resultado vinculado al diagnóstico vigente |
| N035-11 | 7.7 | Informe | 16 o más | Informe emitido y firmado |
| N035-12 | 7.8 | Resultado disponible para consulta | 16 o más | Informe emitido y NOM035_CONTACTO_CONSULTA configurado |
| N035-13 | 7.9 | Periodicidad | 16 o más | NOM035_ESTADO_PERIODICIDAD al corriente, por vencer, vence este mes o vence hoy |
| N035-14 | 8.1 b | Mecanismo de quejas | Todos | Con CANAL_DENUNCIAS_PLATAFORMA = Sí (Axia Compliance o su variante para clientes que solo tienen Axia NOMs): CANAL_DENUNCIAS no vacío y CMP-CP-03 en «Cumple». Sin canal de la plataforma: evidencia cargada de un mecanismo propio del cliente |
| N035-15 | 8.3, 8.4 | Programa cuando el resultado lo exige | 16 o más, si procede | Programa adoptado por la Dirección y al corriente |
| N035-16 | 8.2 i 3 | Detección de necesidades de capacitación al menos cada dos años | Todos | DNC con fecha de cierre dentro del tope (3.11): DNC_FECHA_CIERRE y constancia de la consulta de Axia CYA, o NOM035_DNC_EXTERNA. Cuenta la de cierre más reciente |

**Filas en instalaciones de clientes.** Ninguna fila N035 se crea en una instalación de cliente (LUGAR_TIPO = «Instalación de cliente»). El personal que presta servicios ahí cuenta en las filas de su centro de adscripción (sección 0).

**Evidencia que viene de Axia Compliance** (encargo del 15/12/2026: una sola evidencia para las dos líneas). Aplica cuando CANAL_DENUNCIAS_PLATAFORMA = Sí, con Axia Compliance o con su variante para clientes que solo tienen Axia NOMs:

| Fila de Axia Compliance | Qué acredita | Fila N035 que la lee | Cómo |
|---|---|---|---|
| CMP-CP-01 Protocolo acordado | Procedimiento de actuación y seguimiento ante violencia laboral (8.2 g 2) | N035-04 | Se muestra como evidencia; no cambia el estado de N035-04, que depende de las acciones del capítulo 8 y del programa |
| CMP-CP-02 Protocolo difundido con firma | Difusión de las medidas contra la violencia laboral (5.7 b) | N035-08 | Requisito b) de la fila |
| CMP-CP-03 Procedimiento del canal difundido | Mecanismo de quejas (8.1 b) y su difusión (5.7 d) | N035-14 y N035-08 | Requisito de N035-14 y d) de N035-08 |

Reglas de lectura:
- Las filas CMP-CP se calculan por empresa; la NOM-035 aplica el mismo estado a cada centro.
- «Cumple» en CMP-CP cuenta como cumplido; ámbar de CMP-CP-02 o 03 deja la fila N035 «En curso»; rojo o pendiente la deja «Pendiente».
- La evidencia se enlaza, no se copia: quien tenga acceso abre el registro en Axia Compliance.
- **Versiones nuevas del canal y del protocolo (v1.5; avisos del 27/12/2026).** Si el protocolo cambia y pide un acuerdo nuevo, CMP-CP-01 y CMP-CP-02 conservan el estado de la versión vigente hasta que se acuerde la nueva. Si el procedimiento del canal cambia, CMP-CP-03 baja mientras el personal confirma la lectura, y N035-14 y N035-08 d) bajan con él («En curso» o «Pendiente», según su color). No es un incumplimiento: el mecanismo sigue funcionando, y la pantalla lo explica: «Falta que el personal confirme la versión nueva del procedimiento».
- **Constancias de negativa (v1.5).** CMP-CP-02 cuenta también a quien se negó a firmar el protocolo ante dos testigos, en un conteo aparte. Se lee igual que antes; nunca se muestra como firma.
- **N035-01 no lee CMP-CP-01.** El encargo pedía tomar la evidencia de N035-01 de CMP-CP-01 a 03, pero el 5.1 exige una política por escrito con los incisos a) a c), y el protocolo acordado es otro documento (LFT, art. 132, fr. XXXI; NOM-035, 8.2 g). Si N035-01 se diera por cumplida con el protocolo, la autoridad podría tener por incumplido el 5.1 al no ver la política. N035-01 sigue con NOM035-PO o COMP-PO-035, y el protocolo cuenta en N035-04.

**Políticas de Axia Compliance que apoyan el capítulo 8** (v1.4; encargos del 22/12/2026). Aplica solo con LINEA_ESTADO de Axia Compliance = Activa. Todas se muestran en N035-04 y, si el programa del centro tiene la acción indicada, se ofrecen como soporte de esa acción:

| Política | Filas que se leen | Qué acredita | Acciones que apoya | Límite |
|---|---|---|---|---|
| Trabajo flexible (COMP-TF) | CMP-TF-04, consulta anual de horarios | Participación del personal en la definición de los horarios (8.2 e) 1) | D12 | La consulta es aparte de los cuestionarios de la NOM-035: ni se mezclan ni se cruzan sus respuestas |
| Trabajo flexible (COMP-TF) | CMP-TF-01, política publicada; CMP-TF-03, acuerdo sobre emergencias familiares; CMP-TF-06, emergencias y consultas atendidas | Apoyos para emergencias familiares, con los casos y los mecanismos definidos de común acuerdo (8.2 e) 3 y tabla del 10.2) | D13 | Sin CMP-TF-03 en «Cumple» falta el acuerdo, y la evidencia de D13 se muestra incompleta. Los casos de violencia familiar no se cuentan ni se muestran. Si COMP-TF cambia, CMP-TF-03 conserva el estado del acuerdo anterior mientras rija la versión anterior; la nueva no se publica sin su propio acuerdo (v1.5) |
| Prevención de la fatiga (COMP-PF) | CMP-PF-01, política publicada; CMP-PF-07, descansos | Pausas y descansos (8.2 b) 2) y límites a las jornadas (8.2 e) 2) | D04 y D11 | Sus pausas cubren solo las tareas de riesgo (conducir, operar maquinaria, puestos críticos). En los demás puestos, D04 necesita su propia evidencia |
| Puertas abiertas (COMP-PA) | CMP-PA-01, política publicada; CMP-PA-02, acuses; CMP-PA-05, conteo mensual | Participación y comunicación (8.1 c), manejo de conflictos, atención de problemas y mecanismos de comunicación (8.2 a) 1, 3 y 4, y c) 3), comunicación directa con las jefaturas y medio para que el personal opine (8.2 h) 1 y 3; v1.5) | D09, D17, D19, D20 y D22 | Se muestra solo si las tres filas están en «Cumple»; si no, no aparece ni se marca como faltante, porque la política es opcional. **Nunca acredita N035-14:** el mecanismo de quejas del 8.1 b) es el canal |

Reglas de lectura:
- **No cambian ningún estado.** N035-04 sigue dependiendo de las acciones del capítulo 8 y del programa. Una política publicada prueba que la medida existe, no que se aplica en ese centro; si por sí sola diera «Cumple», la autoridad podría encontrar un programa sin ejecutar.
- Como soporte de una acción, se enlaza con su fecha. La acción se cierra con la validación de siempre (3.7).
- **Fecha de cada fila (25/12/2026).** CMP-TF-01, CMP-PF-01 y CMP-PA-01: la de publicación de la política. CMP-TF-03: la del acuerdo. CMP-TF-04: la de la consulta. CMP-TF-06, CMP-PF-07, CMP-PA-02 y CMP-PA-05: la del último cálculo. La pantalla dice cuál es («Publicada el…», «Acuerdo del…», «Consulta del…», «Calculado al…»).
- **CMP-PF-07 «Sin datos» (25/12/2026).** Llega así cuando el control de los descansos trabaja en modo Solo archivo. Se muestra «Sin datos», nunca «Cumple» ni como incumplimiento, y no se ofrece como soporte de D04 ni de D11; CMP-PF-01 sí se ofrece.
- **Constancias de negativa (v1.5).** CMP-PA-02 (y CMP-TF-02, que aquí no se lee) cuentan la firma y, aparte, la constancia de negativa ante dos testigos. No cambia la lectura.
- Los estados son por empresa y se aplican a cada centro propio. Solo se muestran conteos, sin nombres, y sin conteos por área.
- La evidencia se enlaza, no se copia.
- Sin Axia Compliance, las acciones se acreditan con evidencia cargada, como hasta ahora.

---

## 15. Diccionario de variables

### 15.1 Reutilizadas (Axia RH y base común)

PATRON_RAZON_SOCIAL, PATRON_NOMBRE_COMERCIAL, PATRON_DOMICILIO, PATRON_ACTIVIDAD, AVISO_CORREO_DATOS, AVISO_URL, CLIENTE_AVISO_PROPIO, CENTRO_NOMBRE, CENTRO_DOMICILIO, CENTRO_REGISTRO_PATRONAL, CENTRO_PLANTILLA_NUM, PERSONA_CENTRO_HISTORIAL, PUESTO, AREA, CLASIFICACION, PUESTO_TIPO_NOM035, JORNADA_TIPO, TRAB_NOMBRE, TRAB_CURP, TRAB_NSS, TRAB_SEXO, TRAB_EDAD, TRAB_EMAIL, TRAB_TELEFONO, TRAB_DOMICILIO, TRAB_ESTADO_CIVIL, TRAB_ESCOLARIDAD, TRAB_EXPERIENCIA_LABORAL, FECHA_INICIO, TIPO_RELACION, CT_DOMICILIO (solo adscripción), RESPONSABLES_NOMS, REP_NOMBRE, FIRMA_SELLO_EMPRESA, LUGAR_FIRMA, FECHA_FIRMA, CANAL_DENUNCIAS (nombre canónico desde el 13/12/2026; COMPLIANCE_MEDIO_QUEJAS es su equivalencia), CANAL_DENUNCIAS_PLATAFORMA, DENUNCIAS_ENLACE, LINEA_ESTADO, COMPLIANCE_PROTOCOLO_ACUERDO_FECHA (solo para la advertencia de 3.12; v1.5), NOTIF_REMITENTE_NOMBRE, NOTIF_CORREO_REPORTES, NOTIF_DOMINIO, NOTIF_TIPO, LUGAR_TIPO, CLIENTE_INSTALACION_*. Por pedir a Axia RH (encargo del 08/12/2026): CENTRO_ACTIVIDAD (centro, texto, opcional).

### 15.2 De otras líneas

COMP-PO-035, COMPLIANCE_PO_ACUSE, COMPLIANCE_PO_ACUSE_VIGENTE y COMPLIANCE_PO_EVALUACION (Axia Compliance; v1.5; 3.12 y 3.13), estados de CMP-CP-01 a CMP-CP-03 (Axia Compliance, por empresa), estados y fechas de CMP-TF-01, 03, 04 y 06, CMP-PF-01 y 07, y CMP-PA-01, 02 y 05 (Axia Compliance, por empresa, sin nombres; v1.4), propuesta de acciones de la ruta de entorno (Axia Compliance, sin datos del folio), CSH_CANALIZACION (NOM-019), NOM037_AVISO con NOM037_AVISO_TIPO y NOM037_AVISO_DESCRIPCION (NOM-037, solo AV-1 de acontecimiento traumático severo), programa y diagnóstico de la NOM-030, NOM030_DESTINO_CANALIZACION (precarga de 3.1), MATRIZ_OBLIGACIONES, DATOS_SENSIBLES_ACCESO, AEXIS_MEMBRETE (plataforma), MATRIZ_CAPACITACION_NOM (plataforma), DNC_FECHA_CIERRE y constancia de la consulta (Axia CYA, por centro), perfiles y usuarios temporales (Axia Plataforma).

### 15.3 Del módulo

Definición completa (nivel, tipo y validación) en el apartado «Impacto en el sistema» de cada documento de diseño:

| Grupo | Variables | Documento |
|---|---|---|
| Configuración NOMs (se captura en el paso 1 de la ruta, 3.1) | NOM035_RESPONSABLE, NOM035_RESPONSABLE_CEDULA, NOM035_CANALIZACION_DESTINO (opción y, si es externa, nombre), NOM035_CONTACTO_CANALIZACION (lista de una a tres personas, del personal o externas con nombre y correo), NOM035_CONTACTO_DUDAS, NOM035_CONTACTO_CONSULTA, NOM035_FIRMANTE_PROGRAMA; en «Opciones avanzadas»: NOM035_DIAS_CANALIZACION, NOM035_GRUPO_MIN, NOM035_PERIODO_MESES, NOM035_ALERTA_MESES, NOM035_DIAS_AJUSTE_TRAMO, NOM035_ACCESO_DIAS; de la carga: CARGA_MAPEO_NOMINA, CARGA_CLAVE_UBICACION | Esta especificación, 3.1 y 7.1; Matriz de permisos; Carga |
| Política de prevención | NOM035_POLITICA_VERSION / NOM035_POLITICA_FECHA (evento, empresa), NOM035_POLITICA_DIFUSION (evento, centro: medio, fecha y evidencia; al menos uno por centro; con «portal con acuse», número de personas por tipo de acuse, v1.5), NOM035_POLITICA_REVISION (evento, empresa: fecha, persona, resultado). Se usan también sin Axia NOMs (3.13) | Modelo NOM035-PO, apartado G; 3.12 |
| Carga y evento | NOM035_FECHA_CORTE, NOM035_VENTANA_INICIO, NOM035_VENTANA_FIN, NOM035_MODALIDAD, NOM035_ORIGEN_DATOS, NOM035_FUENTE_CARGA, NOM035_CARGA_CONTROL, NOM035_CEDULA_PERIODO, NOM035_PLANTILLA_CONFIRMADA, PLANTILLA_CONFIRMA_NOMBRE, PLANTILLA_CONFIRMA_CARGO, PLANTILLA_CONFIRMA_FECHA_HORA, NOM035_ACTUALIZACION_ACTIVA, ACTUALIZACION_AVISO_FECHA_HORA, NOM035_GUIAS, NOM035_CANALES, NOM035_INDICACIONES_APLICACION, NOM035_RECORDATORIOS, NOM035_FOLIO_EVENTO | Carga; Flujo |
| Acceso y aplicación | NOM035_CODIGO_ACCESO, NOM035_ENLACE, NOM035_ENLACE_ACTUALIZACION, NOM035_ACCESO_VENCE, NOM035_URL_ACCESO, NOM035_REMITENTE, NOM035_AVISO_VERSION, NOM035_AVISO_ACEPTADO, NOM035_AVISO_FECHA_HORA, NOM035_INVITACION_FECHAS, NOM035_ESTADO, NOM035_ENVIO_FECHA_HORA, NOM035_FOLIO, NOM035_SELECCIONADO, NOM035_JUSTIFICACION, NOM035_ASISTIDA, NOM035_APLICACION_TIPO, NOM035_GUIA1_MOTIVO (v1.3: lista cerrada «Escrito de la persona (6.5)» / «Hecho en el centro» / «Canalización de la comisión» / «Aviso de teletrabajo (AV-1)»; obligatorio en la Guía I individual; se precarga cuando la abre una tarea). NOM035_REMITENTE es derivada: igual a NOTIF_REMITENTE_NOMBRE (v1.3; antes repetía su regla) | Aviso; Flujo |
| Muestra y cierre | NOM035_MUESTRA_N, NOM035_MUESTRA_CUOTAS, NOM035_SORTEO, NOM035_SUSTITUCIONES, NOM035_PRORROGAS, NOM035_RESUMEN_AVANCE, NOM035_RESUMEN_CIERRE, NOM035_CIERRE_FECHA_HORA, NOM035_UNIVERSO_NUM, NOM035_CONCLUIDAS_NUM | Flujo; Salidas |
| Calificación y Guía I | NOM035_TRAMO, NOM035_GUIA1_RESULTADO, NOM035_GUIA1_FECHA_AVISO, NOM035_CANALIZADO, NOM035_VALORACION (v1.5: el resultado agrega «No autorizó», que genera NOM035-NA y no admite motivo; 3.8 bis; se usa también sin Axia NOMs), NOM035_CDOM, NOM035_CCAT, NOM035_CFINAL, NOM035_NIVEL_MAX_CENTRO, NOM035_DOMINIOS_ALERTA, NOM035_HONORARIOS_ALERTA | Calificación; Flujo; Alerta y registros |
| Reporte y salidas | NOM035_HALLAZGOS, NOM035_DIMENSIONES_PCT, NOM035_PREGUNTAS_CRITICAS, NOM035_MAPA_GRUPOS, NOM035_FOCOS, NOM035_COMPARATIVO, NOM035_VISTA_EMPRESA (evento, Sí / No, la marca AEXIS al emitir el reporte), NOM035_TABLA_GENERAL, NOM035_TABLA_CATEGORIAS, NOM035_DOC_VERSION, NOM035_MEMBRETE_VERSION, NOM035_ENVIOS, NOM035_ENVIO_DESTINATARIOS, NOM035_DIFUSION, NOM035_DIFUSION_FECHA | Salidas |
| Informe y programa | NOM035_INFORME_ACTIVIDADES, NOM035_INFORME_RESULTADOS, NOM035_INFORME_FECHA, NOM035_CONCLUSIONES, NOM035_RECOMENDACIONES, NOM035_PROGRAMA_TIPO, NOM035_PROGRAMA_ALCANCE (v1.3: evento; «Todo el centro» o lista de áreas del centro con al menos NOM035_GRUPO_MIN respuestas en el evento, más descripción opcional; valida 6.4, punto 4; define las personas de CAP-035-01), NOM035_PROGRAMA_ACCIONES, NOM035_ACCION_ORIGEN (v1.3: evento, por acción; «Programa» / «Canal de denuncias»; lo ven AEXIS, RH y la Dirección; no se imprime), NOM035_PROGRAMA_ADOPCION, NOM035_PROGRAMA_VALIDADOR, NOM035_PROGRAMA_RESUMEN, NOM035_PROGRAMA_VIGENTE, NOM035_PROGRAMA_FECHA, NOM035_EVALUACION_POSTERIOR_FECHA, NOM035_IA_BORRADOR | Informe y programa |
| Entregadas a la NOM-030 (derivadas) | NOM035_EVALUACION_VIGENTE, NOM035_FECHA_EVALUACION, NOM035_NIVEL, NOM035_PROPORCION | Esta especificación, 10.1 |
| Entregadas a Axia CYA (derivadas) | NOM035_RESULTADOS_DNC (centro y área; sin nombres) | Esta especificación, 10.2 |
| Contacto externo | NOM035_CONFIDENCIALIDAD_ACEPTACION (evento, persona usuaria: persona, fecha y hora, versión del texto; sin ella el contacto externo queda inactivo) | Esta especificación, 11 |
| DNC (fila N035-16) | NOM035_DNC_EXTERNA (evento, centro: documento; fecha de cierre obligatoria y no futura; quien carga; fecha de carga), NOM035_AVISO_DNC_ACUSE (evento, persona usuaria y centro: persona, fecha y hora, versión del texto) | Esta especificación, 3.11 |
| Periodicidad, registros y accesos | NOM035_ULTIMA_EVALUACION_MES, NOM035_ULTIMA_EVALUACION_FECHA, NOM035_PROXIMA_EVALUACION_MES, NOM035_ESTADO_PERIODICIDAD, NOM035_REGISTROS_58, NOM035_BITACORA_ACCESOS, NOM035_EXPEDIENTE_INSPECCION | Alerta y registros; Matriz de permisos |
| Plataforma | AEXIS_MEMBRETE, NOM035_UMBRAL_COBERTURA, NOM035_CATALOGO_ACCIONES, NOM035_NUMERALES_PERMITIDOS, catálogo de ítems y cortes (con la columna nueva CAP_RELACIONADA, Sí / No por dominio y por dimensión; carga inicial en 10.2), NOM035_AVISO_DNC_TEXTO (texto con versión; versión 1 aprobada el 07/12/2026) | Salidas; Informe y programa; 3.11 y 10.2 |

### 15.4 Eliminadas (no programar)

- NOM035_CONSERVACION_ANOS: conservación fija de 5 años.
- NOM035_PLANTILLA_TOTAL: sustituida por CENTRO_PLANTILLA_NUM.
- CENTRO_TRABAJO_NOMBRE y CENTRO_TRABAJO_DOMICILIO: sustituidas por CENTRO_NOMBRE y CENTRO_DOMICILIO.
- Uso de NOM030_DIAS_AJUSTE_TRAMO en la NOM-035: sustituido por NOM035_DIAS_AJUSTE_TRAMO (C18).
- NOM035_PERFILES (v1.2): los perfiles los asigna Axia Plataforma (sección 11).
- AEXIS_CORREO_ALERTAS (v1.3): no existe en la plataforma; los avisos a AEXIS van por perfil (7.3) y, en un correo, la dirección para reportar un envío por error es NOTIF_CORREO_REPORTES.
- Regla propia de NOM035_REMITENTE (v1.3): ahora lee NOTIF_REMITENTE_NOMBRE.
- SINDICALIZADO (v1.4): Axia RH ya no registra quién está sindicalizado (decisión E11 del usuario, 06/12/2026). En la Guía V lo contesta la persona. La respuesta se usa solo en la evaluación: no se copia al expediente ni a otra línea.

---

## 16. Dependencias

| Destino | Encargo | Bloquea |
|---|---|---|
| Axia Plataforma | Conteo común por centro con la excepción de las instalaciones de clientes (sección 0), para no calcularlo en cada NOM (propuesta para Cerebro; mientras, lo calcula el módulo); registro en NOTIF_TIPO del aviso de valoración clínica a AEXIS por perfil; usuario maestro; AEXIS_MEMBRETE; perfiles asignados en «Usuarios»; usuario temporal para contactos de canalización externos; DATOS_SENSIBLES_ACCESO y bitácora inalterable; tareas programadas diarias y mensuales; correo de dominio neutro, SMS o mensajería; códigos de un solo uso; motor de gráficas imprimibles; motor de IA con lista cerrada; plan anual de cumplimiento; MATRIZ_CAPACITACION_NOM | Códigos, correo y perfiles: sí. Los demás no (sin membrete, las salidas de AEXIS van en hoja blanca con aviso; sin IA, AEXIS redacta a mano; sin usuario temporal no se admiten contactos externos, porque no podrían aceptar el compromiso de confidencialidad, y AEXIS atiende la canalización) |
| Axia Compliance | **v1.5:** COMPLIANCE_PO_ACUSE por persona y versión, y aviso si cambia COMP-PO-035. Ya expuesto (diccionario v1.39, 13.21). **Atendido el 23/12/2026:** estado y fecha de las filas CMP-TF, CMP-PF y CMP-PA de la sección 14. Atendido el 21/12/2026 (canal v1.2, 2.3, 8 y 9.2): estado y fecha de CMP-CP-01 a CMP-CP-03 por empresa, y propuesta de acciones de la ruta de entorno sin datos del folio (COMPLIANCE_ENTORNO_PROPUESTA). Antes ya atendidos: adopción de NOM035-PO, CANAL_DENUNCIAS como nombre canónico, variante para clientes que solo tienen Axia NOMs | No (sin las filas CMP-TF, CMP-PF y CMP-PA, esa evidencia no se muestra y nada cambia de estado; sin los estados CMP-CP, N035-08 y N035-14 se acreditan con evidencia cargada; sin canal, la política usa los medios de respaldo y el bloque de quejas de la versión para el personal no se imprime) |
| NOM-019 | Envío de CSH_CANALIZACION de tipo «acontecimiento traumático severo» | No |
| NOM-037 | Envío del AV-1 de tipo «acontecimiento traumático severo», con la persona y el acceso a la descripción para NOM035_RESPONSABLE | No (sin él, el responsable abre la Guía I individual a mano con el motivo «Escrito de la persona (6.5)») |
| NOM-030 | Recepción de las variables de 10.1 (C22), de NOM035_PROGRAMA_VIGENTE y NOM035_PROGRAMA_FECHA; acción D01 | No |
| Axia CYA | Recepción de acciones de capacitación (CAP-035-01); exponer DNC_FECHA_CIERRE y la constancia de la consulta por centro; consumir NOM035_RESULTADOS_DNC | No (sin Axia CYA, la fila N035-16 se acredita con NOM035_DNC_EXTERNA) |
| Axia RH | PERSONA_CENTRO_HISTORIAL con centro de adscripción y lugar de prestación (incluida la instalación de cliente); eventos de baja y cambio de centro; CENTRO_ACTIVIDAD (centro, texto, opcional; encargo del 08/12/2026); acuse de lectura de la política en el portal y entrega al alta | Sí para la modalidad 1, salvo CENTRO_ACTIVIDAD (sin ella se usa PATRON_ACTIVIDAD) y el acuse (sin él, la difusión se registra por otro medio) |
| Contrato AEXIS–cliente | Encargo de datos, respaldo, confidencialidad, devolución; membrete; uso de IA; evaluación exigida por cambio de tramo a más de 50; acceso a la información durante la conservación | No para programar |

---

## 17. Pendientes que no bloquean

Ninguno propio.

Cerrados en la v1.3: nombre canónico del medio de quejas (CANAL_DENUNCIAS, Axia Compliance, 13/12/2026) y P-1, acciones de la ruta de entorno en el programa (decisión del usuario del 18/12/2026: acción del catálogo, sin datos del folio, validada por AEXIS; sin programa, medida del capítulo 8).

---

## 18. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Centro de 12 personas | NOM035_TRAMO = ≤15; el evento solo aplica la Guía I; no hay informe ni programa; N035-13 «No aplica» |
| 2 | Centro de 30 personas; una sin correo ni celular y sin hoja impresa marcada | No se puede abrir la ventana hasta asignarle hoja impresa |
| 3 | Centro de 100 personas (57 H y 43 M) con muestra | n = 80; cuotas 46 y 35 (suma 81); constancia del sorteo con semilla |
| 4 | Persona no seleccionada en la muestra | Contesta solo la Guía I |
| 5 | Intento de enviar con una pregunta sin contestar | Bloqueado |
| 6 | Guía I: un «Sí» en la sección I y un «Sí» en la sección II | Requiere valoración; T9 en el momento, sin respuestas; pantalla final igual que las demás |
| 7 | Guía I: un «Sí» en la sección I, dos en la III y uno en la IV | No requiere valoración |
| 8 | Negativa al aviso | Constancia y alerta; ninguna guía; puede aceptar después mientras la ventana siga abierta |
| 9 | Centro de 20 personas: 15 concluidas al cierre (75 %) | Aviso a AEXIS antes de calificar (umbral de 80) |
| 10 | Centro de más de 50 aplicado a todo el personal, con concluidas por debajo del n | Aviso a AEXIS; el informe lo declara |
| 11 | Muestra con un estrato que no llega a su cuota | No se cierra como «muestra completa»; se ofrecen prórroga, sorteo complementario o «muestra incompleta» con motivo |
| 12 | Grupo con 4 respuestas y NOM035_GRUPO_MIN = 5 | Oculto en la versión para la Empresa; se oculta también el siguiente más chico o se agrupan en «Otros» |
| 13 | Una persona con Cfinal medio | Programa obligatorio con M01, M02 y M03; alcance por área si el grupo cumple el mínimo |
| 14 | Ningún Cfinal medio y dominio «Violencia» en medio | Documento «Acciones recomendadas» con D27 a D29 marcadas como recomendadas |
| 15 | Nivel máximo «muy alto» sin M06 en el borrador | La validación lo regresa |
| 16 | Borrador de la IA con un nombre de la plantilla | La validación lo regresa |
| 17 | Evaluación cerrada el 05/01/2026 | Avisos en octubre y diciembre de 2027 y el 01/01/2028; «vence hoy» el 05/01/2028; vencida desde el 01/02/2028, con aviso mensual |
| 18 | Centro que pasa de 48 a 52 personas | Estado «Requiere evaluación por cambio de tramo»; aviso mensual; entra al plan anual con advertencia contra NOM035_DIAS_AJUSTE_TRAMO |
| 19 | Una jefatura busca la lista de pendientes; su área tiene 4 respuestas | No hay lista; no ve resultados de su área |
| 20 | Generar EXP-035 | Sin respuestas, fichas ni registro del 5.8 c); solo el número de canalizaciones |
| 21 | AEXIS sube un membrete nuevo | Los documentos ya emitidos conservan la versión anterior |
| 22 | Canalización de la comisión de tipo «acontecimiento traumático severo» | Tarea al responsable de la NOM-035; Guía I individual con T11 |
| 23 | Persona que contesta fuera de su horario | Se registra la fecha y hora; no se bloquea |
| 24 | Contacto de canalización que es jefe directo de una persona con Guía I positiva | Aviso a AEXIS para valorar otro contacto |
| 25 | Dirección pide la ficha de una persona | Solo AEXIS puede enviarla por la bitácora; queda en NOM035_BITACORA_ACCESOS |
| 26 | Evaluación de 40 personas cerrada y calificada, con el reporte aún sin emitir | NOM035_EVALUACION_VIGENTE = No; al emitir el reporte pasa a Sí y la NOM-030 recibe la fecha y la distribución de Cfinal en porcentajes |
| 27 | Centro de 16 personas con 4 Concluidas y NOM035_GRUPO_MIN = 5 | NOM035_EVALUACION_VIGENTE = No; el diagnóstico de la NOM-030 omite el apartado |
| 28 | Centro que regresa de 52 a 49 personas dentro de NOM035_DIAS_AJUSTE_TRAMO | El requerimiento por cambio de tramo se cancela solo y queda registrado |
| 29 | AEXIS abre el paso 1 de la ruta de la NOM-035 | Cuatro pantallas de preguntas, sin nombres de variables; al terminar, botón al paso 2 («ten tu política de prevención») |
| 30 | Una persona de RH abre el paso 1 | Ve «Lo hace AEXIS» y el estado; no edita ni ve «Opciones avanzadas» |
| 31 | Ya existe NOM030_DESTINO_CANALIZACION | La pregunta 2 llega precargada con ese destino |
| 32 | Dos contactos de canalización; uno es jefe directo de una persona con Guía I positiva | El aviso de esa persona llega solo al otro contacto; aviso a AEXIS |
| 33 | Contacto de canalización externo | Recibe usuario temporal; al quitarlo de la lista, el usuario se desactiva; sus accesos quedan en la bitácora |
| 34 | Cliente con Axia CYA y DNC cerrada en marzo de 2026 | N035-16 «Cumple» hasta el mes de vencimiento por mes calendario; los avisos de vencimiento los da Axia CYA |
| 35 | Cliente sin Axia CYA que carga una DNC externa con fecha de cierre futura | La carga se rechaza: la fecha de cierre no puede ser futura |
| 36 | Cliente sin Axia CYA abre la ruta de la NOM-035 | Ve el aviso con el texto aprobado y el botón «Ya la hice por otro medio: cargarla»; al marcarlo como leído queda NOM035_AVISO_DNC_ACUSE y no vuelve a verlo |
| 37 | DNC de Axia CYA de enero de 2026 y DNC externa de junio de 2026 | Cuenta la de junio; EXP-035, punto 7, lleva el documento externo |
| 38 | Axia CYA consulta NOM035_RESULTADOS_DNC de un centro con un área de 4 respuestas | Esa área no aparece y se aplica la regla contra la resta; las dimensiones llegan solo con el total del centro |
| 39 | Contacto externo único que no ha aceptado el compromiso de confidencialidad; una persona sale con Guía I positiva | El contacto no recibe T9 ni ve datos; AEXIS recibe la alerta y atiende la canalización. Al aceptar, queda registro y el contacto se activa |
| 40 | Centro con CENTRO_ACTIVIDAD vacía y otro con actividad propia | El informe del primero usa PATRON_ACTIVIDAD en el inciso a); el del segundo, CENTRO_ACTIVIDAD |
| 41 | Cliente con solo Axia NOMs llega al paso 2 de la ruta | Genera NOM035-PO precargada; al firmarla, N035-01 pasa a «Cumple» |
| 42 | Política firmada y evento de evaluación abierto | «Antes de comenzar» muestra el enlace; al cierre del evento se registra la difusión «Evaluación NOM-035» del centro con el número de personas; N035-08 cuenta con esa evidencia |
| 43 | Empresa sin canal de la plataforma (CANAL_DENUNCIAS_PLATAFORMA = No) ni Comité | La política dice «por escrito ante Recursos Humanos» y la comisión; investiga quien designe la Dirección; N035-14 queda «Pendiente» hasta que se cargue la evidencia de su mecanismo propio (v1.3) |
| 44 | Se cierra una evaluación | Pendiente «Revisa la política de prevención» para RH; confirmar sin cambios no crea versión nueva |
| 45 | Empresa con un centro propio de 40 personas y 12 personas adscritas a ese centro que prestan servicios en la instalación de un cliente | NOM035_TRAMO del centro = «>50» (52 personas), aunque CENTRO_PLANTILLA_NUM sea 40; las 12 entran al universo y a la evaluación del centro; la instalación no tiene tarjeta, ruta, evento ni filas N035 |
| 46 | Una persona cambia su lugar de prestación del centro a una instalación de cliente, sin cambiar CT_DOMICILIO | No cambia el universo del centro ni su tramo; no se genera aviso de cambio de tramo |
| 47 | Una persona adscrita al centro A presta servicios en la instalación de un cliente y su CT_DOMICILIO cambia al centro B | Sale del universo de A y entra al de B; ambos tramos se recalculan |
| 48 | Centro con personal en instalaciones de clientes y difusión de la política solo por cartel | Advertencia «el cartel o folleto no les llega»; N035-08 no cambia por la advertencia |
| 49 | Modalidad 2: la nómina trae personas que trabajan en la instalación de un cliente | AEXIS las asigna a su centro de adscripción y registra la instalación como lugar de prestación; la instalación no aparece como centro de la NOM-035 |
| 50 | AV-1 de la NOM-037 con tipo «Acontecimiento traumático severo» | Tarea «Atiende el aviso de [persona]» al responsable de la NOM-035, sin el tipo en el título; al abrirla ve la descripción y abre la Guía I individual con motivo «Aviso de teletrabajo (AV-1)» y T11; la comisión solo ve que existe el aviso |
| 51 | La Guía I individual abierta por un AV-1 resulta positiva | T9 a los contactos de canalización y aviso a AEXIS por perfil; canalización como siempre; EXP-035 solo cuenta la canalización |
| 52 | AV-1 por un hecho por el que la persona ya contestó la Guía I | El responsable cierra la tarea con «Ya atendido»; no se abre otra Guía I |
| 53 | AEXIS envía una ficha individual por la bitácora | El correo lleva el asunto y el cuerpo aprobados con NOTIF_REMITENTE_NOMBRE y NOTIF_CORREO_REPORTES; sin adjunto, sin nombre de la persona evaluada ni resultados; la apertura queda en la bitácora |
| 54 | Programa con alcance «Solo algunas áreas» en un centro donde Almacén tiene 3 respuestas y NOM035_GRUPO_MIN = 5 | Almacén aparece deshabilitada con «Se atiende dentro de “Todo el centro”»; CAP-035-01 asigna los cursos solo a las personas de las áreas elegidas a la fecha de la asignación |
| 55 | RH carga una acción de la ruta de entorno en un centro con programa adoptado | Elige una acción del catálogo; no puede capturar número de folio ni personas; queda «Por validar» hasta que AEXIS la valida; luego es una acción del programa con estado y evidencia; su origen no se imprime |
| 56 | La misma carga en un centro de 12 personas | Se registra como medida del capítulo 8 y cuenta como evidencia de N035-04 |
| 57 | Empresa con Axia Compliance y canal activo: CMP-CP-02 en 95 % y CMP-CP-03 en «Cumple» | N035-14 «Cumple»; N035-08 «En curso» hasta que CMP-CP-02 llegue a «Cumple» (y la política esté difundida en el centro) |
| 58 | Cliente que solo tiene Axia NOMs, con la variante de Axia Compliance y canal de la plataforma | La política es NOM035-PO e imprime CANAL_DENUNCIAS; N035-14 lee CANAL_DENUNCIAS y CMP-CP-03; N035-01 sigue con NOM035-PO firmada, no con el protocolo |
| 59 | Persona cuyo puesto tiene CLASIFICACION de confianza contesta la Guía V (v1.4) | «Tipo de personal» llega propuesto como «Confianza», con «no es correcto» para cambiarlo |
| 60 | Persona de un puesto que no es de confianza (v1.4) | «Tipo de personal» llega sin propuesta; la persona elige entre Sindicalizado, Confianza y Ninguno. Con SINDICATO = No ve las mismas tres opciones |
| 61 | Empresa con Axia Compliance: CMP-TF-01, 03, 04 y 06 en «Cumple» y ninguna acción registrada en el centro (v1.4) | Se muestran como evidencia en N035-04, que no pasa a «Cumple» por ello |
| 62 | Programa con D13; CMP-TF-01 en «Cumple» y CMP-TF-03 en ámbar (v1.4) | La evidencia de D13 se muestra incompleta: «Falta el acuerdo con el personal sobre las emergencias familiares» |
| 63 | Programa con D04 en un área administrativa y COMP-PF publicada (v1.4) | COMP-PF se ofrece como soporte con la nota de que sus pausas cubren solo las tareas de riesgo; la acción pide además su propia evidencia |
| 64 | COMP-PA publicada, con CMP-PA-05 en rojo (v1.4) | No se muestra en N035-04 ni se marca como faltante; N035-14 no cambia |
| 65 | Cliente sin Axia Compliance con D13 en su programa (v1.4) | La acción pide la constancia del acuerdo con el personal y el lineamiento difundido, con evidencia cargada |
| 66 | Empresa con NOM035-PO firmada antes de la carátula, sin logotipo; después firma la versión 2 (v1.4) | La versión 1 queda como se firmó. La 2 sale con carátula, la razón social en lugar del logotipo y las dos versiones en el historial; el cambio de carátula no pide otra difusión |
| 67 | COMP-PF publicada con el control de descansos en modo Solo archivo: CMP-PF-01 en «Cumple» y CMP-PF-07 «Sin datos» (25/12/2026) | N035-04 muestra la política con su fecha de publicación y los descansos como «Sin datos»; D11 ofrece solo la política como soporte; ningún estado cambia |
| 68 | Axia Compliance activa, con un canal ajeno a la plataforma: CANAL_DENUNCIAS tiene valor y CANAL_DENUNCIAS_PLATAFORMA = No (v1.5) | Se genera NOM035-PO, que imprime ese canal; nunca COMP-PO-035 |
| 69 | Axia Compliance activa y CANAL_DENUNCIAS_PLATAFORMA = Sí (v1.5) | Se genera COMP-PO-035 con su texto completo; N035-01 la toma como evidencia; NOM035-PO no se ofrece |
| 70 | Empresa con NOM035-PO firmada que después activa Axia Compliance y el canal (v1.5) | NOM035-PO sigue vigente y N035-01 en «Cumple»; pendiente «Firma la nueva versión de la política»; al firmar COMP-PO-035 sigue la misma numeración |
| 71 | Empresa sin canal de la plataforma firma NOM035-PO (v1.5) | Advertencia sobre el protocolo acordado; puede firmar; la bitácora guarda que se mostró |
| 72 | Empresa con Axia RH: de 40 personas, 36 con lectura, 2 con acuse impreso y 2 con constancia ante dos testigos (v1.5) | 40 de 40 con entrega acreditada, con los tres conteos por separado; la constancia no se suma a las lecturas |
| 73 | Empresa sin Axia RH firma NOM035-PO y pone el cartel en su centro (v1.5) | La política no promete confirmación por persona; N035-08 a) con el cartel y su fotografía |
| 74 | Una persona con queja de violencia y señales de afectación decide no autorizar el examen (v1.5) | Resultado «No autorizó» y constancia NOM035-NA, sin motivo; el caso cuenta en N035-06; no aparece en el 5.8 c) ni en EXP-035; RH solo ve el estado de la fila |
| 75 | La misma persona lo autoriza un mes después (v1.5) | Se agrega el nuevo resultado y se conserva la constancia |
| 76 | Un inspector pregunta por los exámenes del 5.6 (v1.5) | Se le informa cuántos se practicaron y cuántas personas no los autorizaron, sin nombres; el 5.8 c) se muestra en consulta |
| 77 | Centro de 12 personas con una queja de violencia y señales de afectación (v1.5) | N035-06 aplica y muestra como fundamento el art. 43, frac. IV, del Reglamento |
| 78 | Cliente con Axia Compliance y sin Axia NOMs que después contrata Axia NOMs (v1.5) | Paso 1 precargado para confirmar; paso 2 hecho con COMP-PO-035 firmada y sus fechas originales; las valoraciones y su bitácora se conservan |
| 79 | El mismo cliente declaró en Axia Compliance «Hecha y vigente» su evaluación (v1.5) | N035-02 o N035-03 siguen «Pendiente»; AEXIS ve la declaración como dato |
| 80 | Se publica una versión nueva del procedimiento del canal y CMP-CP-03 baja a ámbar (v1.5) | N035-14 y N035-08 «En curso», con la explicación de que falta confirmar la lectura; ninguna alerta de incumplimiento |
